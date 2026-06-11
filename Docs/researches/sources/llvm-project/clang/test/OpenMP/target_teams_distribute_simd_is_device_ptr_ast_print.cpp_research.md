# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_is_device_ptr_ast_print.cpp

Source group: `group-005966-8fbc2a391cef`
Grouped report: `Docs/researches/groups/group-005966-8fbc2a391cef_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_is_device_ptr_ast_print.cpp`
- Purpose: AST-print roundtrip test ensuring `is_device_ptr` clauses print back correctly after semantic analysis, including PCH replay and `-fopenmp-simd`.
- Important symbols: member-heavy `SA::func()` with pointers, pointer references, arrays, array references, and struct arrays; template `tmain<T>`; `main()`; `S6` as a simple array element type. `FileCheck` asserts pretty-printed output for `this->`-qualified members and instantiated templates.
- Dependencies/integration: depends on Clang AST printer and PCH deserialization, not codegen. It validates how OpenMP clause expressions are canonicalized in printed C++ source.
- Integration role: protects pretty-printing of member expressions (`this->k`, `this->rg`, etc.), references, array forms, and template substitutions for `is_device_ptr`.
- Risks: exact formatting tests are brittle to whitespace/style changes in the AST printer; the file also carries many unused declarations, so the relevant coverage is narrower than the raw size suggests.
- Study notes: printed output confirms semantic normalization of member accesses to `this->...` and preserves accepted `is_device_ptr` forms across scalar-pointer, array, and reference-to-array cases.
