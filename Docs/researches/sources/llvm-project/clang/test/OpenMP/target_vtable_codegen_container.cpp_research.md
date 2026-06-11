# Research: sources/llvm-project/clang/test/OpenMP/target_vtable_codegen_container.cpp

Source group: `group-005979-03a9cd4df681`
Grouped report: `Docs/researches/groups/group-005979-03a9cd4df681_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_vtable_codegen_container.cpp`
- **Purpose:** checks that OpenMP device codegen emits vtables for a dynamic type used indirectly through a template field inside a mapped object.
- **Important symbols/config:** `Container<T>`, polymorphic `Base`/`Derived`, `Test::v`, and `#pragma omp target map(test)`; `FileCheck` looks for `_ZTV7Derived` and `_ZTV4Base`.
- **Dependencies/integration:** host/device split compile for `nvptx64-nvidia-cuda`, CUDA mode enabled, OpenMP 5.2, `-stdlib=libc++`; verifies device IR symbol emission rather than runtime behavior.
- **Risks/study notes:** the test proves presence of vtable globals, not correctness of mapping layout or virtual dispatch results inside the target region.
