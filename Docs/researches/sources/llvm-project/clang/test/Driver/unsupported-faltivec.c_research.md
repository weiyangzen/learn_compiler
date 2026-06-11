# Research: sources/llvm-project/clang/test/Driver/unsupported-faltivec.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unsupported-faltivec.c`
Negative test for legacy `-faltivec` / `-fno-altivec` spellings on PowerPC Linux. The driver must reject them with migration guidance toward `-maltivec` / `-mno-altivec`, making this mostly a CLI compatibility and diagnostics test.
