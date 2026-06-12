# Research: sources/llvm-project/libc/cmake/modules/compiler_features/check_builtin_fmax_fmin.cpp

**Purpose:** Acts as a compile/link probe for compiler builtin availability: `__builtin_fmax`, `__builtin_fmaxf`, `__builtin_fmin`, `__builtin_fminf`.

**Important APIs/Data Structures:** Probe functions are `try_builtin_fmaxf`, `try_builtin_fminf`, `try_builtin_fmaxf`, `try_builtin_fminf`; each calls the builtin directly so unsupported names or signatures fail compilation.

**Control Flow:** There is no runtime algorithm. The build system compiles this translation unit; success means the compiler accepts the builtin declarations and overloads used here.

**Dependencies:** It intentionally avoids normal libc dependencies and defines `extern "C" void _start() {}` when needed so freestanding checks can link without a hosted runtime.

**Integration Points:** The surrounding CMake feature-check machinery can compile this file to decide whether to define a libc capability variable and whether to enable dependent headers, entrypoints, tests, or compile flags.

**Risks:** These probes test compiler acceptance, not semantic correctness. Builtin probes may pass even when target lowering is suboptimal, and macro probes depend on the included libc property headers being configured with the same include paths and target flags as the actual build.

**Test/Build Signals:** A successful CMake compiler-feature check is the primary signal. Failure should disable the associated optional feature rather than causing unrelated libc targets to build against unsupported types or builtins.
