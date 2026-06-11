# Research: sources/llvm-project/clang/test/Parser/namelookup-bug-2.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/namelookup-bug-2.c`
- Purpose: similar namespace-separation regression, extended with inner struct tags and a label named like the typedef.
- Key details: outer and inner `struct Object` tags coexist with typedef `Object`, and `Object:` is a label while `Object a;` still names the typedef.
- Integration/risk/study notes: useful for label/tag/typedef namespace distinctions.
