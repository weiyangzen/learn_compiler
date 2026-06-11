# Research: sources/llvm-project/clang/test/Driver/arm-dotprod.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-dotprod.c`
Purpose: checks when `+dotprod` is enabled for ARMv8.2/8.3 or certain CPUs and when it is suppressed on targets that default to soft float. Dependencies are `%clang -###` and `FileCheck`; study note: the negative cases explicitly rely on backend disabling because dot-product depends on NEON, so this is not a pure driver-only test.
