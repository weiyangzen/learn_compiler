# Research: sources/llvm-project/libc/cmake/modules/cpu_features/check_AVX512BW.cpp

**Purpose:** Compile-time probe for the `AVX512BW` CPU feature in LLVM libc's target-property system.

**Important APIs/Data Structures:** The only required contract is the `LIBC_TARGET_CPU_HAS_AVX512BW` feature macro from `src/__support/macros/properties/cpu_features.h`.

**Control Flow:** The file includes the CPU feature property header and immediately fails with `#error unsupported` if `LIBC_TARGET_CPU_HAS_AVX512BW` is not defined. There is no runtime execution path.

**Dependencies:** Includes `src/__support/macros/properties/cpu_features.h`. Correct behavior depends on CMake passing the same target architecture and feature flags used by the libc build.

**Integration Points:** CPU feature checks can enable optimized implementations, populate required feature metadata for `add_implementation`, and decide whether multi-implementation tests can run on the host.

**Risks:** This detects compile-time target features rather than runtime CPU dispatch capability. Cross-compiles, native builds with conservative flags, or stale property macros can incorrectly disable or enable optimized implementations.

**Test/Build Signals:** Successful compilation indicates the feature macro is available for this target configuration. Failed compilation should be interpreted as lack of support and should skip dependent implementations/tests.
