# Research: sources/llvm-project/clang/test/CodeGen/attr-counted-by-pr110385.c

Source group: `group-005752-f818df424cae`
Grouped report: `Docs/researches/groups/group-005752-f818df424cae_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-counted-by-pr110385.c`
- Purpose: Regression test for issue `#110385`, covering `counted_by(length)` on a flexible array reached through both a pointer member and an embedded subobject.
- Important symbols/configuration: `struct variable` has `short array[] __attribute__((counted_by(length)))`; `init` is declared with `pass_dynamic_object_size(0)` so CodeGen must synthesize the size argument when `array` is passed.
- Dependencies: Uses `%clang_cc1 -emit-llvm -O2` and `FileCheck`; expected IR loads `length`, sign-extends it, scales by element size `2`, and passes that byte count into `init`.
- Integration role: `test1` verifies chained access through `bucket.growable->array`; `test2` verifies the same computation for inline storage in `bucket2.growable.array`.
- Risks: Bugs here would break dynamic object size propagation across member access chains or fail to compute the flexible-array offset correctly for embedded structs versus pointers.
- Study notes: The core invariant is that the count field is loaded from offset `8` in `variable`, the array base is at offset `12`, and negative lengths are clamped to zero-sized results via `select`.
