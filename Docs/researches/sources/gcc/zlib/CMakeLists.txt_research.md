# Research: sources/gcc/zlib/CMakeLists.txt

**Purpose**

- Defines a standalone CMake build for the vendored zlib library inside the GCC tree.
- Supports shared/static library builds, examples/tests, install rules, and basic platform feature detection.

**Important APIs/data structures**

- CMake modules and probes: `CheckTypeSize`, `CheckFunctionExists`, `CheckIncludeFile`, `CheckCSourceCompiles`, `enable_testing()`.
- Core targets: `zlib` (shared), `zlibstatic` (static), and optional example executables `example`, `minigzip`, `example64`, `minigzip64`.
- Source/header sets: `ZLIB_PUBLIC_HDRS`, `ZLIB_PRIVATE_HDRS`, `ZLIB_SRCS`, and conditional `ZLIB_DLL_SRCS`.

**Control flow**

- Declares install paths and probes for headers, `off64_t`, `fseeko`, and `unistd.h`.
- Applies portability defines such as `_LARGEFILE64_SOURCE` and `NO_FSEEKO` based on probe outcomes.
- Handles an out-of-source-build quirk by renaming a source-tree `zconf.h` if present.
- Configures `zlib.pc` and generated `zconf.h`, then builds shared and static library targets with platform-specific naming/version rules.
- Adds install rules for libraries, headers, manpages, and pkg-config metadata.
- Optionally builds and registers example/test executables.

**Dependencies**

- Requires CMake plus a working C compiler.
- Depends on the bundled zlib source files, `zlib.pc.cmakein`, `zconf.h.cmakein`, and optional Windows resource/compiler support.

**Integration points**

- Provides an alternative build entrypoint for zlib outside GCC's Autotools flow.
- Encodes platform-specific ABI naming and install metadata that external consumers may rely on.

**Risks**

- This is effectively a vendored upstream build script; divergence from GCC's Autotools build can cause feature skew.
- The source-tree `zconf.h` rename is intrusive, though only triggered for out-of-source builds.
- Platform branches for MinGW/Cygwin/AIX/macOS carry different naming/linker semantics that are easy to regress.

**Test/build signals**

- Successful configuration detects file-support features and produces generated `zconf.h`/`zlib.pc`.
- Successful builds create `zlib` and `zlibstatic`, plus example binaries when `ZLIB_BUILD_EXAMPLES=ON`.
- `enable_testing()` plus `add_test(example ...)` provide a small execution signal for the example program.
