# Research: sources/llvm-project/clang/test/CodeGen/attr-counted-by-pr88931.c

Source group: `group-005752-f818df424cae`
Grouped report: `Docs/researches/groups/group-005752-f818df424cae_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-counted-by-pr88931.c`
- Purpose: C regression test for `counted_by` on a nested flexible array and for a case where the argument to `init` is not the annotated array itself.
- Important symbols/configuration: `struct foo::bar` contains `int count; int array[] __attribute__((counted_by(count)));`; `init` again uses `pass_dynamic_object_size(0)`.
- Dependencies: Expected IR scales count by `4` for `int` elements and passes that to `init`. The second case expects `-1`, meaning no usable dynamic-size fact was derived.
- Integration role: `test1` is the positive case for `init(p->array)`; `test2` proves Clang should not infer array bounds when the whole enclosing `struct bux *` is passed instead.
- Risks: Easy place for over-aggressive propagation. If the compiler treats the enclosing object as if it were the counted array, it would fabricate an invalid dynamic size.
- Study notes: This file is small but clarifies the boundary: only the annotated member access gets special lowering, not arbitrary enclosing objects.
