# Research: sources/llvm-project/clang/lib/CodeGen/CGDeclCXX.cpp

Source group: `group-004876-c8f0ff67765c`
Grouped report: `Docs/researches/groups/group-004876-c8f0ff67765c_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGDeclCXX.cpp`
Purpose: implements C++-specific declaration codegen around global/static initialization and destruction. It generates per-variable init functions, TU/module init aggregators, cleanup/dtor registration, guarded init branches, and helper stubs for `atexit`/TLS destructor registration.

Important symbols/configuration:
- Per-variable init/destroy helpers: `EmitDeclInit`, `EmitDeclDestroy`, `EmitDeclInvariant`, `EmitCXXGlobalVarDeclInit`, `EmitCXXGuardedInit`.
- Registration helpers: `createAtExitStub`, `createTLSAtExitStub`, `registerGlobalDtorWithAtExit`, `registerGlobalDtorWithLLVM`, `unregisterGlobalDtorWithUnAtExit`.
- Function factories: `CreateGlobalInitOrCleanUpFunction`, `EmitPointerToInitFunc`.
- Global init orchestration: `EmitCXXGlobalVarDeclInitFunc`, `EmitCXXThreadLocalInitFunc`, `EmitCXXModuleInitFunc`, `EmitCXXGlobalInitFunc`, `EmitCXXGlobalCleanUpFunc`.
- CodeGenFunction emitters: `GenerateCXXGlobalVarDeclInitFunc`, `GenerateCXXGlobalInitFunc`, `GenerateCXXGlobalCleanUpFunc`, `generateDestroyHelper`.
- Priority/name helpers: `getTransformedFileName`, `getPrioritySuffix`.
- Guarded branch weighting: `EmitCXXGuardedInitBranch` uses different expected frequencies for TLS vs local guards.

Dependencies:
- C++ ABI layer: `CGCXXABI` drives guarded init, destructor registration, module initializer mangling, `this`-return compatibility.
- ObjC/OpenMP/OpenCL/HIP/CUDA hooks: ARC autorelease pool around global init functions, OpenMP threadprivate init emission, OpenCL kernel conversion for init functions, HIP/CUDA device-init calling conventions.
- LLVM IR/runtime linkage: synthesized helper functions, `llvm.global_ctors` / dtors equivalents, COMDAT selection, function attributes, sanitizer function attrs.

Integration role:
- Converts static storage C++ semantics into concrete runtime entry points and registration artifacts.
- Sits above `CGDecl.cpp`’s static-local mechanics and below ABI/runtime lowering.
- Handles TU-wide and module-wide ordering/aggregation, including C++20 named-module initializer dependencies.

Risks:
- Initialization ordering is explicitly nuanced: priority buckets, lex order, COMDAT-based vague linkage behavior, and named-module import ordering all matter.
- The comments note a conformance gap: inline global source-order init is not fully guaranteed when using `llvm.global_ctors`.
- Destructor registration depends on ABI signature compatibility and address-space handling; mismatches fall back to helper functions or null arguments in OpenCL cases.
- Device modes special-case away some initialization or retag init functions as kernels; target-specific regressions are plausible.
- Guard variables are used for weak/linkonce/TLS template cases; incorrect guarding would cause double-init or skipped init.

Study notes:
- Read this file as “how Clang lowers C++ static lifetime semantics into helper functions plus registration.”
- Separate the layers: per-variable init, grouped init functions, then module/TU aggregation.
- The comments around COMDAT/vague linkage and C++20 modules are especially important for linker-visible behavior.
