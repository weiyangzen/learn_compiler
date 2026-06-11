# Research: sources/llvm-project/clang/include/clang/AST/OSLog.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/OSLog.h`
- Purpose: defines AST-side analysis for computing the runtime buffer layout used by `os_log()` / `os_trace()` builtins.
- Important symbols: `OSLogBufferItem` models one serialized argument slot with kind, expression, size, privacy flags, and optional mask type; `OSLogBufferLayout` aggregates items and computes total size plus summary/argument-count bytes; `computeOSLogBufferLayout(...)` is the entry point.
- Dependencies/configuration: depends on `ASTContext`, `Expr`, and `CharUnits`. Item kinds align with format-string analysis concepts: scalar, count, string, raw pointer, ObjC object, wide string, errno, and mask.
- Integration role: bridges format-string semantic analysis to concrete ABI/runtime buffer serialization for Apple logging builtins, including privacy metadata and non-scalar-copy behavior.
- Risks: buffer protocol is byte-encoded (`descriptor` and `size` bytes per item), so kind/flag changes are ABI-sensitive. `os_trace()` permits only scalar items, while `os_log()` supports richer items; callers must enforce the stricter mode elsewhere.
- Study notes: the header makes the on-wire model clear: 2-byte header, then per-item descriptor/size/data. Privacy and “non-scalar or mask” summary bits are derived from item properties, not stored independently.
