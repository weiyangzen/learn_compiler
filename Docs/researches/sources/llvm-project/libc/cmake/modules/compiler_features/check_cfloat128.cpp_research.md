# Research: sources/llvm-project/libc/cmake/modules/compiler_features/check_cfloat128.cpp

**Purpose:** Acts as a compile probe for complex `_Float128` support.

**Important APIs/Data Structures:** The important data surface is the feature macro gate `LIBC_TYPES_HAS_CFLOAT128`. `check_ext_vector_type.cpp` also declares an `ext_vector_type(1)` boolean vector.

**Control Flow:** The file intentionally uses preprocessor failure rather than runtime checks. If the macro is absent or false, `#error unsupported` causes the CMake feature test to fail.

**Dependencies:** Includes `src/__support/macros/properties/complex_types.h`. These included libc macro headers compute the feature macros from compiler and target properties.

**Integration Points:** The surrounding CMake feature-check machinery can compile this file to decide whether to define a libc capability variable and whether to enable dependent headers, entrypoints, tests, or compile flags.

**Risks:** These probes test compiler acceptance, not semantic correctness. Builtin probes may pass even when target lowering is suboptimal, and macro probes depend on the included libc property headers being configured with the same include paths and target flags as the actual build.

**Test/Build Signals:** A successful CMake compiler-feature check is the primary signal. Failure should disable the associated optional feature rather than causing unrelated libc targets to build against unsupported types or builtins.
