# Research: sources/llvm-project/clang/test/Index/getcursor-pp-pch.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/getcursor-pp-pch.c`
Preprocessor cursor-location test with and without PCH. The source uses typedef `T`, macro-expanded function name `OBSCURE(func)`, and macro-expanded declaration `OBSCURE(T) DECORATION value;`; run lines compare cursor results from the header and main file in both direct-include and PCH-backed modes. Integration is detailed-preprocessing-record location fidelity; study note: the leading blank lines are likely preserving exact line numbers for `%s:5`/`%s:6` queries.
