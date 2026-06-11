# Research: sources/llvm-project/clang/test/Lexer/has_feature_exceptions.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_exceptions.cpp`
Purpose: checks `__has_feature(cxx_exceptions)` against driver and cc1 exception flags. Important symbols/config: `foo()` is emitted only when C++ exceptions are truly enabled; `-fexceptions` alone in cc1 is not enough without `-fcxx-exceptions`. Dependencies/integration: distinguishes generic exception support flags from C++ exception semantics. Risks/study notes: important if driver and frontend flags are ever refactored.
