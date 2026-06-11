# Research: sources/libabigail/tests/data/test-abidiff-exit/test-non-leaf-array-v1.c

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-non-leaf-array-v1.c`
Purpose: changed version of the non-leaf array fixture, widening `struct buzz::a` from `int` to `long` while leaving `struct flexible` textually unchanged. The same global `var` and by-value `fun` keep the enclosing type present in the ABI. Integration role is to verify whether abidiff treats the nested element-type change as non-leaf rather than as a direct top-level layout change on `flexible`. Risk/study note: zero-length array semantics are compiler-specific, so this test is tightly coupled to the producer used for debug info.
