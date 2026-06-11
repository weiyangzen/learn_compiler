# Research: sources/llvm-project/clang/test/Sema/arm-layout.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-layout.c`
ABI layout regression for ARM APCS vs AAPCS. Using `check(...)` macros, it verifies struct size, alignment, and field offsets for cases involving `double`, `long double`, bit-fields, and aligned bit-fields, switching expectations on `__ARM_EABI__`. Integration role is hard ABI layout preservation.
