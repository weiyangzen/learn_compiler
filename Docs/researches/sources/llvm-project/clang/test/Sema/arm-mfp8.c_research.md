# Research: sources/llvm-project/clang/test/Sema/arm-mfp8.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-mfp8.c`
Negative C semantic test for scalar `__mfp8` when FP8 support is disabled. It asserts casts to/from integer-like types are rejected because `__mfp8` is not treated as a normal arithmetic type here. This complements richer C++/vector coverage in the next file.
