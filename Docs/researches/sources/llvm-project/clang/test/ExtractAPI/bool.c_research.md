# Research: sources/llvm-project/clang/test/ExtractAPI/bool.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/bool.c`
Golden-output ExtractAPI test for C `bool` declarations via `<stdbool.h>`. It proves `bool` is serialized as type identifier `c:b` in declaration fragments and function signatures, with stable JSON structure after generator normalization.
