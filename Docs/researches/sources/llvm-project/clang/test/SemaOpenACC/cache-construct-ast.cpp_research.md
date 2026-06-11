# Research: sources/llvm-project/clang/test/SemaOpenACC/cache-construct-ast.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/cache-construct-ast.cpp`
Purpose: AST dump test for OpenACC `cache` constructs, including array elements, array sections, member arrays, multidimensional arrays, and template instantiations. `use`, `S::StructUse`, and `templ_use<T>` verify `OpenACCCacheConstruct` plus `ArraySubscriptExpr`/`ArraySectionExpr` shapes, and intentionally “bad references” yield empty var lists. Dependencies: OpenACC parsing plus PCH replay. Integration role: stabilizes AST representation of cache operands across plain, member, and dependent array forms. Risk/study note: array-to-pointer decay and dependent `ArraySectionExpr` typing are the most fragile parts.
