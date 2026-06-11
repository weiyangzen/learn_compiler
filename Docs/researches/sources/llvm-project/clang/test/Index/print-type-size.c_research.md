# Research: sources/llvm-project/clang/test/Index/print-type-size.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/print-type-size.c`
Purpose: check field `sizeof`, `alignof`, and `offsetof` reporting for flexible array members in ordinary structs, anonymous structs, and anonymous unions. The file is targeted to `x86_64-pc-linux-gnu`.

Important symbols/configuration: `struct Foo`, `struct Bar` with anonymous sub-struct, `struct Baz` with anonymous union, and `-test-print-type-size`. Dependencies are Clang record-layout calculations and libclang exposure of non-constant/incomplete array sizes (`sizeof=-2`). Risk is layout-sensitive but constrained by a fixed target triple.

Study notes: offsets like `64/0` and `128/64` show hierarchical offsets within anonymous aggregates, which is the nontrivial part here.
