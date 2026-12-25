# 参与贡献

## 开发环境

- 言序 1.2.1 或更高的 1.x 稳定版；
- Git；
- 不需要第三方包、时区数据库或网络服务。

## 本地验证

在仓库根目录执行：

```sh
yanxu 包 .

find src tests examples benchmarks -type f -name '*.yx' -print | while IFS= read -r file; do
  yanxu 格 "$file" | cmp - "$file"
  yanxu 查 "$file"
done

yanxu 试 tests --json

for file in tests/*.yx examples/*.yx benchmarks/*.yx; do
  yanxu 字节 "$file"
done

yanxu 兼容 tests --json
yanxu 兼容 examples --json
yanxu 文 src/言时.yx /tmp/API.md
cmp docs/API.md /tmp/API.md

yanxu 包 更新 .
yanxu 编 . -o /tmp/yanxu-datetime.yxb --release
```

## 规格要求

- 日期改动覆盖闰年、月末夹取、周/季度边界和 1–9999 年范围；
- 解析改动覆盖正常、截断、重复、错序、未消费尾部、超长和安全整数溢出；
- 时区改动覆盖 UTC、正负偏移、`±14:00`边界和时刻往返；
- 时间段改动覆盖 ISO 往返、小数秒、负值、非固定单位和范围失败；
- 排序改动覆盖升/降序、相同时刻稳定性、来源不变和资源上限；
- 时钟和定时器改动覆盖负值、溢出、倒退、大量漏失周期、取消和用户错误传播；
- 新增抛出路径使用稳定 `YANSHI_`代码，解析路径同时提供无异常入口。

## 性能约束

不得让下列性质退化：

- 日期时间比较复用已缓存日序号，为常数时间；
- 日期时间排序为 `O(n log n)`且对同一时刻保持输入顺序；
- 重复定时器跨越漏失周期为常数步；
- 解析器对输入长度线性，不为非法输入生成无界中间结果。

改变算法、默认上限或时间戳计算时，必须运行 `benchmarks/`并同步架构、性能、安全与迁移文档。

## 公开 API

公开名称、参数顺序、返回形状、历法移动、时区转换、排序稳定性、定时器节拍和逻辑错误代码都属于 1.x 兼容边界。新增公开 API 后必须重新生成 `docs/API.md`，并同步 README、指南、兼容策略和更新记录。

实现辅助法不得声明为公开。必须改变 1.x 稳定边界时，先记录迁移路径并按主版本变更处理。

## 提交粒度

每个提交聚焦一个可验证步骤。不要把无关格式化、行为改动和文档重写混在同一提交。
