# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderx3t110.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderx3t110.c`
Purpose: checks a more advanced ThunderX preset. Important rows include `CCIDX`, `DPB`, `FCMA`, `JSCVT`, `LRCPC`, `PAN2`, `PAuth`, `RAS`, and `UAO`, which positions it between the old ThunderX family and newer Neoverse-class CPUs. Integration role: vendor-specific regression coverage for feature progression across CPU generations. Risk/study note: the exact mix of Armv8.2/v8.3 features is the main contract here.
