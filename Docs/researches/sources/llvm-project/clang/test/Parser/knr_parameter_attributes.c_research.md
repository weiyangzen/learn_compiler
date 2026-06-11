# Research: sources/llvm-project/clang/test/Parser/knr_parameter_attributes.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/knr_parameter_attributes.c`
- Purpose: verifies attributes on both prototyped and K&R-style parameter declarations.
- Key details: `__unused__` appears on a modern parameter and in the old-style parameter declaration list; both should parse cleanly under C99 with warnings-as-errors.
- Integration/risk/study notes: good niche coverage for legacy declarator syntax plus attributes.
