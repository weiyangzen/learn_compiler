# Research: sources/llvm-project/clang/test/OpenMP/nvptx_declare_target_var_ctor_dtor_codegen.cpp

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_declare_target_var_ctor_dtor_codegen.cpp`
- Purpose: checks `declare target` handling for variables with initialization/destruction, including host/device emission of globals and ctor/dtor registration.
- Important symbols/configuration: functions `foo/bar/baz/doo/car/caz`, global `static int c`, struct `S` with destructor, and global `S cd`. RUN lines test normal OpenMP and `-fopenmp-simd`, plus PCH reuse.
- Dependencies/integration: FileCheck validates `@llvm.global_ctors`, `@llvm.global_dtors`, visibility on device, and that target code in `maini1()` reads the correct global `c`. Metadata checks on host confirm exported target variable entries.
- Risks/study notes: dual host/device expectations make this sensitive to visibility, linkage, and ctor lowering details. The SIMD-only mode is a guardrail: no OpenMP runtime/offload symbols should appear there.
