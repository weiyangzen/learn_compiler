# Research: sources/llvm-project/clang/test/Frontend/cfi-unchecked-callee-attribute-n3037.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/cfi-unchecked-callee-attribute-n3037.c`
Purpose: tests C23/N3037 impact on `cfi_unchecked_callee`-decorated function pointer members and struct redefinition rules. Symbols/config: macro `CFI_UNCHECKED_CALLEE`, repeated `field_attr_test`, `func_t`. Deps/integration: attribute-bearing function type equivalence under changing C standard rules. Risks/study: same spelling is accepted differently before and after C23.
