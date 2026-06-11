# Research: sources/llvm-project/clang/test/Sema/warn-type-safety.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-type-safety.c`
Validates front-end parsing and semantic constraints for the type-safety attributes themselves. It checks wrong arity, out-of-bounds parameter indices, non-constant arguments, non-pointer targets, wrong declaration kinds, tag-kind mismatches, null-pointer exemptions, typedef’d `char` compatibility, `argument_with_type_tag`, and 64-bit magic tag values. This is the attribute contract test beneath the MPI/HDF5-style integration tests.
