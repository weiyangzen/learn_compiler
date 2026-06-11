# Research: sources/llvm-project/clang/test/Preprocessor/cxx_oper_keyword_ms_compat.cpp

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/cxx_oper_keyword_ms_compat.cpp`
Purpose: verifies `-fms-extensions` allows defining away all C++ keywords, including operator names. Important symbols/configuration: mass `#define` list for essentially every keyword; prior use of operators before redefinition. Dependencies: MS compatibility mode in lexer/preprocessor. Integration role: preserves MSVC source compatibility. Risks: broad keyword list means any exception in MS mode will break this fast. Study notes: after definitions, the file simply emits each token to prove it preprocesses away.
