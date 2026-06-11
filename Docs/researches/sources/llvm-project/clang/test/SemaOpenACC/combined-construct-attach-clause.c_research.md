# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-attach-clause.c

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-attach-clause.c`
Purpose: C semantic validation for `attach` on combined constructs. It accepts pointer variables and pointer members, rejects scalars, arrays, array elements of non-pointer type, sub-arrays, composite objects, address-of expressions, and use on plain `loop`. Integration role: checks both “expected pointer” typing and the stricter operand-form rules for attach lists. Risk/study note: distinction between a valid pointer variable and an invalid expression yielding a pointer is deliberate.
