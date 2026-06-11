# Research: sources/llvm-project/clang/test/OpenMP/declare_simd_ast_print.cpp

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_simd_ast_print.cpp`
- Purpose: C++ AST printer test for `declare simd` across templates, members, references, arrays, `this`, and explicit specializations.
- Important symbols/config: free `add_1`, templates `h<C,V>` and `foo<N>`, class `VV`, template class `TVV<X,T>`, use of `linear(ref/uval)`, `aligned`, `uniform(this,...)`.
- Dependencies: C++ template specialization printing, member-function directive attachment, AST printer clause canonicalization.
- Integration role: ensures directives attached to templates and members survive instantiation and print with evaluated constant expressions (`16 * 2`, `64 * 2`).
- Risks/study notes: explicit specialization comments note UB if pragmas diverge from primary template; file is a good map of how Clang stores and reproduces pending template directives.
