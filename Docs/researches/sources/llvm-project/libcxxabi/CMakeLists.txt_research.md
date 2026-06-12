# Research: sources/llvm-project/libcxxabi/CMakeLists.txt

## Purpose
Top-level CMake entry point for configuring libc++abi as part of LLVM runtimes or standalone builds.

## Important APIs/Data Structures
Defines cache options for exceptions, assertions, warnings, unwinder selection, static/shared libraries, threading API, installs, bare-metal mode, terminate behavior, new/delete definitions, and test configs. It initializes `LIBCXXABI_*` flag/library variables and defines `get_sanitizer_flags`.

## Control Flow
The file sets module paths, rejects in-source and MSVC-target builds, declares options, chooses test configs, computes output/install directories, includes flag helpers and `config-ix`, adds compile/link definitions and sanitizer/thread/exception flags, locates libunwind headers, then adds `include`, `src`, and optionally `test`/`fuzz`.

## Dependencies
Depends on LLVM/runtimes CMake modules, GNU install dirs, compiler-rt helpers, libc and libunwind detection, and the sibling libc++ source tree.

## Integration Points
Feeds configuration to `include/CMakeLists.txt` and `src/CMakeLists.txt`. It also coordinates with LLVM_ENABLE_RUNTIMES and libc++ headers.

## Risks
Many platform branches mean option combinations can fail late. `LIBCXXABI_USE_LLVM_UNWINDER` requires `libunwind` in enabled runtimes. Static-only testing can accidentally use a system dynamic ABI library, which the comments call out.

## Test/Build Signals
CMake status messages show the selected test config and linked support libraries. Fatal errors catch unsupported build modes early.
