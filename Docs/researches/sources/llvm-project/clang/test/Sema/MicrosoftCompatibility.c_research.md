# Research: sources/llvm-project/clang/test/Sema/MicrosoftCompatibility.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/MicrosoftCompatibility.c`
Purpose: broad C-mode Microsoft compatibility test. Important coverage includes forward-declared enums under `MSVCCOMPAT`, out-of-range enumerators, `__declspec` handling, missing `size_t` outside compat mode, and typedefs of function types using `inline`, `__inline`, and `__forceinline`. Role: this is a dense regression bucket for MSVC-compat parsing/sema differences; risk is high diagnostic sensitivity.
