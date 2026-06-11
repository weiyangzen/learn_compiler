# Research: sources/llvm-project/clang/test/CIR/CodeGen/template-specialization.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/template-specialization.cpp`
Purpose: tests class template partial specialization and full specialization selection in codegen. Important symbols are `Templ<T,U>`, partial specialization `Templ<T,int>`, `X<T>`, `X<int>`, global `t`, and callers `test_double`, `test_int`, `test_short`; checks mainly ensure the right specialized record type and specialized member body are emitted. Dependencies: `x86_64`, `-Wno-unused-value`, and the standard CIR/LLVM/OGCG comparisons. Integration role: it is a frontend-to-codegen sanity test that CIR sees already-specialized AST entities and names/types them correctly. Risk/study note: this file is lightweight semantically; most breakage here would signal template instantiation/naming regressions rather than low-level CIR lowering bugs.
