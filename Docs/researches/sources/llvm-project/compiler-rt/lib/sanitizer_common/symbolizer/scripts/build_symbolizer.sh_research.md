# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/symbolizer/scripts/build_symbolizer.sh

## Purpose
`build_symbolizer.sh` builds a self-contained optimized relocatable object that embeds LLVM symbolization code for sanitizer runtimes.

## Important APIs/Data Structures
The script expects one output object path and uses environment variables such as `CLANG`, `FLAGS`, `LLVM_SRC`, and `ZLIB_SRC`. It defines tool variables for clang, clang++, llvm-tblgen, opt, llvm-ar, and llvm-link.

## Control Flow
It resolves source roots, validates tools, builds or copies zlib, configures and installs static libc++/libc++abi, configures and builds selected LLVM libraries with LTO-friendly flags, compiles `sanitizer_symbolize.cpp` and `sanitizer_wrappers.cpp`, links all bitcode into `all.bc`, internalizes all but the sanitizer symbolizer API list, emits `symbolizer.o`, checks undefined globals against `global_symbols.txt`, and copies the result to the requested output.

## Dependencies
It depends on bash, git or a provided zlib tree, CMake, Ninja, clang/LLVM tools, lld, zlib, libc++ runtimes, selected LLVM libraries, and the symbolizer source files.

## Integration Points
It is invoked from the symbolizer CMake custom command to produce `RTSanitizerCommonSymbolizerInternal.<arch>.o` for sanitizer_common targets.

## Risks
The script performs nested builds and can be slow or network-dependent when cloning zlib. Tool version mismatches and target flags can break the internal build. The undefined-symbol diff is strict and must be updated when LLVM dependencies change.

## Test/Build Signals
Build signals are `Success!`, a copied output object, successful `ninja` sub-builds, and no unexpected added undefined symbols in the diff against `global_symbols.txt`.
