# Research: sources/llvm-project/clang/test/CodeGenCXX/address-space-cast-coerce.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/address-space-cast-coerce.cpp`
- Purpose: AMDGCN ABI/codegen regression for arithmetic on a 1-lane `ext_vector_type` wrapper with unions/inheritance, ensuring result coercion is lowered correctly.
- Key points: `my_vector_base`, `my_vector_type`, and `operator+` construct `char1`; `mane()` expects the add to return/coerce through `i16`, then truncate back to `i8` before storing. Risks/study notes: the interesting behavior is ABI coercion of single-element vector-like types, not address spaces despite the filename.
