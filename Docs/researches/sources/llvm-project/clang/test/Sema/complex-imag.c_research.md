# Research: sources/llvm-project/clang/test/Sema/complex-imag.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/complex-imag.c`
Purpose: tests `__real`/`__imag` lvalue/rvalue behavior on scalar and complex operands. It verifies that taking the address of `__imag` is only valid for complex lvalues.
Important symbols/config: `f1`..`f4` compare plain `int`/`double` with `_Complex int`/`_Complex double`; `f5` is a regression using relational comparison on `&__real__ a`/`&__imag__ a`. Integration role: constrains GNU complex extensions’ value category rules. Risks/study notes: addressability is the key semantic axis; `__imag` of a non-complex scalar is treated as an rvalue zero.
