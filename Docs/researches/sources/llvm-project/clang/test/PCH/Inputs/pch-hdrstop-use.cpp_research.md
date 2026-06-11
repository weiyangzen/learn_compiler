# Research: sources/llvm-project/clang/test/PCH/Inputs/pch-hdrstop-use.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/pch-hdrstop-use.cpp`
Purpose: consumer for `#pragma hdrstop` PCH-through-header-stop tests. Important symbols are includes of `pch-through1.h` / `pch-through2.h`, local `bar()`, declaration `int pch();`, and `main()` combining all contributions. Dependencies/integration: split-PCH boundary handling around `#pragma hdrstop`. Risk/study note: AST dump checks ensure entities after the hdrstop boundary are not accidentally captured.
