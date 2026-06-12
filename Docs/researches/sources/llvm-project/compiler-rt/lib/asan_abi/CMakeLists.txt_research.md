# Research: sources/llvm-project/compiler-rt/lib/asan_abi/CMakeLists.txt

## Purpose
This CMake file defines the ASan stable ABI support component and, on Apple, builds a static `clang_rt.asan_abi` runtime from the ABI shim source.

## Important APIs/Data Structures
Important variables are `ASAN_ABI_SOURCES`, containing `asan_abi_shim.cpp`, and `ASAN_ABI_HEADERS`, containing `../asan/asan_interface_internal.h` and `asan_abi.h`. It declares the `asan_abi` compiler-rt component and the `RTASAN_ABI` object library on Apple.

## Control Flow
The file always sets source/header lists and includes the parent runtime directory. It adds the `asan_abi` component, then conditionally creates object and static runtime libraries only when `APPLE` is true.

## Dependencies
It depends on compiler-rt CMake functions `add_compiler_rt_component`, `add_compiler_rt_object_libraries`, and `add_compiler_rt_runtime`, plus variables such as `SANITIZER_COMMON_SUPPORTED_OS`, `ASAN_ABI_SUPPORTED_ARCH`, `SANITIZER_COMMON_CFLAGS`, and `WEAK_SYMBOL_LINK_FLAGS`.

## Integration Points
It builds the shim that maps traditional ASan compiler-emitted symbols to stable ABI symbols declared in `asan_abi.h`.

## Risks
Non-Apple platforms currently do not build the runtime here. ABI source and header lists must stay synchronized with compiler-emitted ASan entry points.

## Test/Build Signals
On Apple, successful creation of `RTASAN_ABI` and `clang_rt.asan_abi` confirms the stable ABI shim compiles for supported architectures.
