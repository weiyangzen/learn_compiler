# Research: sources/llvm-project/clang/test/Sema/attr-aligned.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-aligned.c`
Purpose: tests `aligned` attribute limits, power-of-two enforcement, target-specific maximum size, interaction with `packed`, typedefs, arrays, members, and over/under-aligned types. Important symbols are globals `x/y/z/g0`, typedefs like `ueber_aligned_char` / `underaligned_longlong`, structs `C/D/E`, and static-size assertions encoded as array bounds. Dependencies are target ABI alignment rules for Darwin and IAMCU. Integration role: locks down both diagnostics and resulting type/object alignments visible to layout/codegen. Risks/study notes: the GH50534 case uses a huge `__int128_t` expression to stress constant folding before limit checking.
