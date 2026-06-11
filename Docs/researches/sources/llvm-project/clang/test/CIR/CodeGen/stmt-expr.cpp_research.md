# Research: sources/llvm-project/clang/test/CIR/CodeGen/stmt-expr.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/stmt-expr.cpp`
Purpose: regression coverage for GNU statement-expressions in CIR, including temporary materialization, cleanup emission, and GNU `__real__` over complex results. Important symbols are `A`, `with_dtor`, `test1`, `cleanup`, and `gnu_statement_extension`; the checks specifically assert `cir.scope`, `cir.cleanup.scope`, copy-construction into a result temporary, and complex extraction via `cir.complex.real`. Configuration uses `x86_64-unknown-linux-gnu`, `-fclangir`, plus CIR->LLVM and OGCG comparisons. Integration role: it validates that CIR preserves statement-expression lifetime rules and maps them to LLVM control flow and storage patterns compatible with classic codegen. Risk/study note: several checks are shape-sensitive rather than semantic-only, so CFG or temporary-placement refactors can legitimately break this test even when behavior stays correct.
