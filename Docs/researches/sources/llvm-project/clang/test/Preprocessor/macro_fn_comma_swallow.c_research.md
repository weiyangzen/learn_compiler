# Research: sources/llvm-project/clang/test/Preprocessor/macro_fn_comma_swallow.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_fn_comma_swallow.c`
Purpose: tests GNU comma-swallowing with `, ## __VA_ARGS__`. Important symbols are `X2`, `X3`, `X4`, and `X5`, covering empty varargs and token-paste corner cases. Integration role: validates GCC-compatible omission of the preceding comma when variadic args are empty. Study note: this is extension behavior, not ISO C behavior.
