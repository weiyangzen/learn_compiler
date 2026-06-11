# Research: sources/llvm-project/clang/test/Index/preamble-reparse-warn-end-of-file.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/preamble-reparse-warn-end-of-file.c`
Purpose: ensure repeated reparses of a file ending mid-function report clean diagnostics without suppressing the already-indexed declaration. The file intentionally ends after `void test() {`.

Important symbols/configuration: temporary empty header include, `-test-load-source-reparse 2`, stdout checks for `FunctionDecl=test`, and stderr checks for repeated `expected '}'`. Dependencies are recovery from EOF syntax errors in reparse mode. Risk is duplicated or unstable diagnostics, or lost AST nodes.

Study notes: this file proves libclang can still index the function declaration start even when the body is incomplete.
