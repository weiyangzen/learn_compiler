# Research: sources/llvm-project/compiler-rt/cmake/caches/hexagon-linux-clangrt.cmake

## Purpose
This cache preset configures Hexagon Linux compiler-rt runtime libraries other than builtins. It targets `hexagon-unknown-linux-musl` and enables sanitizer, XRay, profile, GWP-ASan, libFuzzer, MemProf, and context profiling families.

## Important APIs/Data Structures
Important cache settings include `LLVM_DEFAULT_TARGET_TRIPLE=hexagon-unknown-linux-musl`, `COMPILER_RT_USE_LLVM_UNWINDER=ON`, `COMPILER_RT_BUILD_BUILTINS=OFF`, `COMPILER_RT_BUILD_SANITIZERS=ON`, `COMPILER_RT_BUILD_XRAY=ON`, `COMPILER_RT_BUILD_PROFILE=ON`, `COMPILER_RT_BUILD_GWP_ASAN=ON`, `COMPILER_RT_BUILD_LIBFUZZER=ON`, `COMPILER_RT_BUILD_MEMPROF=ON`, `COMPILER_RT_BUILD_CTX_PROFILE=ON`, `CAN_TARGET_hexagon=1`, `SANITIZER_CXX_ABI=libc++`, `SANITIZER_CXX_ABI_INTREE=ON`, and `COMPILER_RT_USE_BUILTINS_LIBRARY=ON`.

## Control Flow
There is no conditional flow. The file presets the CMake cache to build a broad runtime set for Hexagon Linux while relying on separately supplied builtins.

## Dependencies
It depends on a Hexagon Linux/musl toolchain, in-tree libc++ for sanitizer C++ ABI support, an LLVM unwinder, and an available compiler-rt builtins library.

## Integration Points
`config-ix.cmake` consumes these runtime toggles and `CAN_TARGET_hexagon` when computing `COMPILER_RT_HAS_*` variables. Runtime library CMake files then decide which Hexagon libraries to instantiate.

## Risks
This is a high-surface preset: enabling many runtime families exposes platform support gaps quickly. Setting `COMPILER_RT_BUILD_BUILTINS=OFF` while using builtins requires the external or in-tree builtins library to be available.

## Test/Build Signals
Configure should report Hexagon as targetable and evaluate supported runtime families. Build output should include sanitizer/profile/XRay/fuzzer/memprof targets rather than builtins.
