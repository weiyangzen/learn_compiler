# Research: sources/llvm-project/clang/test/CIR/CodeGen/thread-local-in-func.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/thread-local-in-func.cpp`
Purpose: extensive coverage for function-local `thread_local` objects in C++20, including scalar initialization, constructors, destructors, ctor+dtor combinations, guard variables, and `__cxa_thread_atexit` registration. Important symbols are the guard globals `_ZGVZ...`, TLS locals `_ZZ...`, structs `Ctor`, `Dtor`, `CtorDtor`, and functions `test_int`, `test_ctor`, `test_dtor`, `test_ctordtor`; CIR checks use `cir.get_global thread_local`, `cir.local_init`, guard loads/stores, and explicit destructor registration calls. Dependencies: `-mmlir --mlir-print-ir-before=cir-lowering-prepare` for pre-pass checks plus CIR/LLVM/OGCG after lowering. Integration role: it validates the full lowering strategy for per-thread local statics, not just storage class emission. Risks/study notes: this is ABI/runtime-heavy; differences between CIR-lowered LLVM and OGCG around `llvm.threadlocal.address` usage are called out as acceptable shape differences, so semantic focus matters more than identical instruction placement.
