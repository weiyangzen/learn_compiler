# Research: sources/llvm-project/libunwind/include/__libunwind_config.h

## Purpose
This public configuration header defines libunwind version, target architecture macros, context/cursor storage sizes, highest DWARF register numbers, ARM EHABI selection, and AArch64 pointer-authentication support.

## Important APIs/Data Structures
Important macros include `_LIBUNWIND_VERSION`, `_LIBUNWIND_ARM_EHABI`, `_LIBUNWIND_TARGET_*`, `_LIBUNWIND_CONTEXT_SIZE`, `_LIBUNWIND_CURSOR_SIZE`, and `_LIBUNWIND_HIGHEST_DWARF_REGISTER`. It enumerates architecture-specific size/register constants for x86, x86_64, PPC, ARM/AArch64, OR1K, MIPS, SPARC, RISC-V, VE, S390X, LoongArch, and wasm.

## Control Flow
Preprocessor branches select either native-only architecture definitions or broad cross-unwinding definitions. Within native-only mode, target compiler macros choose exactly one architecture block or error on unsupported targets. Pointer-authentication feature checks define authenticated unwinding support when both call and return signing are enabled.

## Dependencies
The header is consumed by `libunwind.h` and `unwind.h`, and must match register storage definitions in implementation headers such as `Registers.hpp`.

## Integration Points
`unw_context_t` and `unw_cursor_t` sizes in `libunwind.h` depend directly on `_LIBUNWIND_CONTEXT_SIZE` and `_LIBUNWIND_CURSOR_SIZE`. Build options in CMake define `_LIBUNWIND_IS_NATIVE_ONLY`, `_LIBUNWIND_IS_BAREMETAL`, and related support macros.

## Risks
Incorrect size constants break ABI because public structs expose fixed arrays. New architecture support requires synchronized updates across this header, register implementations, assembly save/restore, and tests.

## Test/Build Signals
Compiling libunwind and downstream code on each supported architecture validates preprocessor selection. ABI tests should verify context/cursor sizes and register numbering stability.
