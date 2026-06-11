# Research: sources/llvm-project/clang/test/CoverageMapping/trymacro.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/trymacro.cpp`
Purpose: checks try/catch coverage mapping when `try`, `catch`, and `return` are introduced through macros, including nested macro-expanded try blocks. Important symbols are `RETURN_BLOCK`, `TRY`, `CATCH`, `TRY2`, `TRY3`, `TRY4`, and `fn1`–`fn5`; integration is source-location attribution across EH syntax assembled by macros. Study note: cross-file `Expansion` DAG checks are the hard part here.
