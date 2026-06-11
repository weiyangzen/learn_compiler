# Research: sources/llvm-project/clang/test/Sema/array-bounds-ptr-arith.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/array-bounds-ptr-arith.c`
Warning test for `-Warray-bounds-pointer-arithmetic`. It covers pointer arithmetic past fixed arrays, typedef-wrapped arrays, flexible-array strictness modes, and an `asm goto` case that previously crashed. Integration is warning analysis over array provenance, with `-fstrict-flex-arrays` changing expectations.
