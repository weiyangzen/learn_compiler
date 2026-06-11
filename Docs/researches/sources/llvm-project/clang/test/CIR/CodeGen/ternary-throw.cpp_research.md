# Research: sources/llvm-project/clang/test/CIR/CodeGen/ternary-throw.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/ternary-throw.cpp`
Purpose: exercises ternary expressions whose one arm throws, including constant-folded variants and both scalar-reference and aggregate-member results. Important symbols are the `test_cond_*` and `test_agg_cond_*` families; CIR checks assert `cir.ternary`, `cir.alloc.exception`, `cir.throw`, dead-path elimination for compile-time conditions, and null/undef placeholders on unreachable continuations. Dependencies: exceptions enabled via `-fexceptions -fcxx-exceptions` and CIR/LLVM/OGCG comparisons. Integration role: it validates that CIR can treat throwing arms as non-returning operands while still producing the correct result category for the non-throwing arm. Risk/study note: some checked unreachable continuations are intentionally odd-looking; they reflect lowering artifacts and can change if CIR grows stronger unreachable/poison canonicalization.
