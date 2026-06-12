# Research: sources/llvm-project/libc/cmake/modules/compiler_features/check_float16_conversion.cpp

**Purpose:** Acts as a compile/link probe for `_Float16` conversion support to and from float, double, long double, and conditionally `float128`.

**Important APIs/Data Structures:** Defines conversion routines `cvt_from_float`, `cvt_from_double`, `cvt_from_long_double`, `cvt_from_float128`, `cvt_to_float`, `cvt_to_double`, `cvt_to_long_double`, `cvt_to_float128`. The guarded `LIBC_TYPES_HAS_FLOAT128` paths also test interoperability with the `float128` typedef.

**Control Flow:** The file compiles a set of static casts in both directions. Any missing type support or conversion path becomes a compile error before the feature is enabled.

**Dependencies:** Includes `include/llvm-libc-macros/float16-macros.h`, `include/llvm-libc-types/float128.h` and requires `LIBC_TYPES_HAS_FLOAT16`; `LIBC_TYPES_HAS_FLOAT128` enables extra conversions.

**Integration Points:** The surrounding CMake feature-check machinery can compile this file to decide whether to define a libc capability variable and whether to enable dependent headers, entrypoints, tests, or compile flags.

**Risks:** These probes test compiler acceptance, not semantic correctness. Builtin probes may pass even when target lowering is suboptimal, and macro probes depend on the included libc property headers being configured with the same include paths and target flags as the actual build.

**Test/Build Signals:** A successful CMake compiler-feature check is the primary signal. Failure should disable the associated optional feature rather than causing unrelated libc targets to build against unsupported types or builtins.
