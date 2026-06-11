# Research: sources/llvm-project/clang/test/Headers/stdbool.cpp

Source group: `group-005826-46b55f8ebd64`
Grouped report: `Docs/researches/groups/group-005826-46b55f8ebd64_research.md`

## `sources/llvm-project/clang/test/Headers/stdbool.cpp`
Purpose: test GNU-compatibility shims for `<stdbool.h>` in C++. Important symbols/config: compares `gnu++98`, `gnu++11`, and conforming `c++98`; checks `_Bool`, `bool`, `true`, and `false` macro definitions, preserves user macro `zzz`, and verifies `extern bool x;` parses. Dependencies: `<stdbool.h>`. Integration role: ensures compatibility mode does not leak into conforming mode and that user macros survive the header. Risks/study: depends on language mode and GNU compatibility semantics, not codegen.
