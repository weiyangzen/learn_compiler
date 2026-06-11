# Research: sources/llvm-project/clang/test/Driver/mingw-implicit-extension-windows.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mingw-implicit-extension-windows.c`
Purpose: verifies that MinGW links add an implicit `.exe` suffix when `-o` has no extension, but preserve explicit non-`.exe` suffixes. Integration role: output-file naming policy test for Windows GNU targets. Risk: small but user-visible behavior.
