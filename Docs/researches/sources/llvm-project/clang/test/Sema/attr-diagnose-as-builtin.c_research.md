# Research: sources/llvm-project/clang/test/Sema/attr-diagnose-as-builtin.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-diagnose-as-builtin.c`
Purpose: validates `diagnose_as_builtin` by mapping user functions onto builtin diagnostic behavior, especially fortify-style overflow checks. Important symbols are `test_memcpy`, `memcpy2`, `mysscanf`, and a long list of failures covering nonexistent/non-builtin targets, wrong arity, non-integer mapping indices, type mismatches, late redeclaration, variadics, and C++ member/template restrictions. Integration role: connects Sema attribute validation to later builtin-format/fortify diagnostics by treating the annotated function as if it were the builtin. Risks/study notes: the file is explicit that parameter types must currently match exactly modulo qualifiers/canonicalization.
