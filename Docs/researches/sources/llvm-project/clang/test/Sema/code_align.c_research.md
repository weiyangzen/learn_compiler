# Research: sources/llvm-project/clang/test/Sema/code_align.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/code_align.c`
Purpose: exhaustive semantic test for `[[clang::code_align(N)]]` on loop statements in both C and C++11. RUN lines split expected diagnostics into shared, C-only, and C++-only constant-expression behavior.
Important symbols/config: `foo`, `foo1`, `check_code_align_expression`, and C++ templates `code_align_dependent`, `bar3`, `bar4` cover placement rules, arity, power-of-two/range validation, duplicate/conflicting attributes, template instantiation, and constant-expression evaluation. Integration role: this is the main Sema contract for the loop attribute before AST/IR stages. Risks/study notes: error text is heavily normalized here; target-independent but language-mode-sensitive, especially for integral constant expression notes and dependent template arguments.
