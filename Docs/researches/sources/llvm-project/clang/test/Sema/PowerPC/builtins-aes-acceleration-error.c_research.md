# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-aes-acceleration-error.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-aes-acceleration-error.c`
Purpose: negative sema coverage for new paired AES and Galois-field builtins. Important symbols are `__builtin_aes_*_paired`, `__builtin_galois_field_mult*`, `__vector_pair`, and `vector unsigned char`, with checks for invalid immediate ranges, type mismatches, and missing `future-vector`/`paired-vector-memops` features. Role: signature-and-feature enforcement for a large new builtin family.
