# Research: sources/llvm-project/llvm/lib/Support/Z3Solver.cpp

Source group: `group-006393-bcf7dc2a69c6`
Grouped report: `Docs/researches/groups/group-006393-bcf7dc2a69c6_research.md`

## `sources/llvm-project/llvm/lib/Support/Z3Solver.cpp`
- Purpose: LLVM SMT solver backend implementation using Z3, compiled only when `LLVM_WITH_Z3` is enabled.
- Important symbols/configuration: RAII wrappers `Z3Config`, `Z3Context`, `Z3Sort`, `Z3Expr`, `Z3Model`; solver implementation class `Z3Solver`; statistics wrapper `Z3Statistics`; factory `CreateZ3Solver()`.
- Dependencies: Z3 C API, LLVM `SMTAPI`, `APFloat`, `APSInt`, `ScopeExit`, native formatting; conditional compilation on `LLVM_WITH_Z3`.
- Integration role: adapts LLVM’s abstract SMT interface to Z3, covering bitvectors, booleans, floating-point, model extraction, solver parameters, push/pop scopes, and statistics.
- Risks: extensive manual refcounting against Z3 handles means copy/assignment correctness is critical; caches store `Z3Sort`/`Z3Expr` in `std::set` by profiling identity; several conversion paths assert on unsupported bitwidth/semantic mismatches rather than graceful recovery; no backend exists when LLVM is built without Z3.
- Study notes: floating-point operations default to round-to-nearest-even; large integer literals fall back to decimal-string construction; `getInterpretation` only works for expressions with model interpretations as constants/apps.
