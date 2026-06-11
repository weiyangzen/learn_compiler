# Research: sources/llvm-project/clang/test/OpenMP/parallel_firstprivate_codegen.cpp

Source group: `group-005894-1ab10b6c8690`
Grouped report: `Docs/researches/groups/group-005894-1ab10b6c8690_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_firstprivate_codegen.cpp`
Purpose: Large IR regression suite for `firstprivate` lowering in C++ across architectures, language modes, lambdas, blocks, arrays, VLAs, allocators, and object-copy/destruction cases.

Important symbols/configuration:
- Extensive `RUN` matrix:
  - `-fopenmp` and `-fopenmp-simd`
  - 32-bit i386 and 64-bit x86_64
  - ordinary C++, lambdas (`LAMBDA`), blocks (`BLOCKS`), and array/VLA path (`ARRAY`)
  - PCH round-trips
- Core fixtures:
  - `St`: helper object with copy ctor/dtor.
  - `SS`: mixes scalar, bit-field, reference, and array members; constructor contains nested OpenMP regions.
  - `S<T>` / `SST<T>`: template-based object-copy coverage.
  - `g`: volatile aligned global used to make value materialization observable.
- Runtime hooks checked include `__kmpc_fork_call`, `__kmpc_alloc`, `__kmpc_free`, plus `llvm.memcpy`, `llvm.stacksave`, `llvm.stackrestore`.

Dependencies/integration role:
- Verifies how Clang materializes `firstprivate` captures for:
  - scalars passed by value
  - arrays copied into outlined locals
  - class objects copied via copy constructors and later destroyed
  - references lowered as copied referent values
  - VLAs and aligned aggregates, including OpenMP allocator clauses
  - nested lambda/block captures interacting with OpenMP outlining
- Also checks ABI-sensitive differences between i386 and x86_64, especially widened argument passing and alignment.

Risks:
- Extremely brittle: any IR canonicalization, ABI tweak, capture-layout change, or destructor emission change can fail many checks.
- The file mixes many concerns, so failures can be noisy and time-consuming to localize.
- `-fopenmp-simd` paths rely on absence of runtime calls, which is a different kind of invariant from the main codegen checks.

Study notes:
- The two main patterns are “plain scalar firstprivate” and “class/array firstprivate via local copies plus ctor/dtor traffic.”
- `SS` is the densest case: it exercises member access, bit-fields, references, nested regions, and lambda/block capture interaction all at once.
- The `ARRAY` branch is the best place to study VLA copying and OpenMP allocator-backed temporary storage.
