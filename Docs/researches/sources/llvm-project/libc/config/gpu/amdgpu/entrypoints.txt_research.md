# Research: sources/llvm-project/libc/config/gpu/amdgpu/entrypoints.txt

**Purpose:** Defines the selected LLVM libc entrypoint target set for GPU amdgpu builds.

**Important APIs/Data Structures:** The file populates `TARGET_LIBC_ENTRYPOINTS`, `TARGET_LIBM_ENTRYPOINTS`, `TARGET_LLVMLIBC_ENTRYPOINTS` with fully qualified CMake targets. It names 673 libc-related targets in total; the largest visible categories are `math` (408), `stdbit` (70), `stdlib` (43), `stdio` (41), `string` (40), `ctype` (30), `complex` (12), `locale` (7).

**Control Flow:** CMake loads the file as declarative data. It initializes `TARGET_LIBC_ENTRYPOINTS`, conditionally appends groups behind feature flags such as `LIBC_TYPES_HAS_FLOAT16`, defines math/vector entrypoint lists where present, and finally combines the active lists into `TARGET_LLVMLIBC_ENTRYPOINTS`.

**Dependencies:** Every listed item is expected to be provided by matching `add_entrypoint_object` or external entrypoint targets elsewhere in libc. Conditional blocks depend on compiler feature variables, experimental-entrypoint flags, and architecture/platform configuration.

**Integration Points:** `LLVMLibCObjectRules.cmake` consults target entrypoint lists to decide which entrypoint objects are real and which are skipped. Header generation also filters declarations against the active entrypoint set.

**Risks:** Missing or misspelled target names become skipped entrypoints, unresolved dependencies, or absent public declarations. Long lists are easy to desynchronize across platforms, especially where math, fixed-point, experimental regex, or vector entries are conditional.

**Test/Build Signals:** CMake configure and building `TARGET_LLVMLIBC_ENTRYPOINTS` validate that each selected target exists and can compile for GPU amdgpu. Platform-specific unit/hermetic tests provide coverage that the entrypoint list matches available headers and implementations.
