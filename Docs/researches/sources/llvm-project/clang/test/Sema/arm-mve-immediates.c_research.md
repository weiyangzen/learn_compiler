# Research: sources/llvm-project/clang/test/Sema/arm-mve-immediates.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-mve-immediates.c`
Large MVE immediate/range test. It covers gather/scatter offsets, lane indices, immediate shifts, narrowing shifts, bitmask immediates for `vbicq/vorrq/vmvnq`, `vidup` power-of-two constraints, and fixed-point `vcvtq_n_*` ranges, all through `<arm_mve.h>`. This is the MVE analogue of the SVE immediate suites and is valuable for mapping frontend encoding constraints.
