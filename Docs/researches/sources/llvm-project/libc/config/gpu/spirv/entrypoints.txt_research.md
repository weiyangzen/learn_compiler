# Research: sources/llvm-project/libc/config/gpu/spirv/entrypoints.txt

## Purpose
Defines the SPIR-V GPU target's small LLVM libc entrypoint set.

## Important APIs/data structures
The file sets `TARGET_LIBC_ENTRYPOINTS` to ctype, errno, string, and strings routines, leaves `TARGET_LIBM_ENTRYPOINTS` empty, and composes `TARGET_LLVMLIBC_ENTRYPOINTS` from those lists.

## Control flow
CMake performs straightforward list assignment and combination. There are no conditional additions or removals in the file.

## Dependencies
Active entries depend on the selected ctype/string/errno implementations being buildable for SPIR-V. No math entrypoint targets are required from this file.

## Integration points
This is consumed by the LLVM libc target configuration machinery for SPIR-V builds and should align with the SPIR-V public header list.

## Risks
The public surface is intentionally narrow; callers expecting parity with NVPTX or Linux will miss math, stdlib, and stdio. Any added header without matching entrypoints could create unresolved symbols.

## Test/build signals
A SPIR-V libc configure/build should verify that all listed labels resolve. Header compile tests and simple string/ctype tests provide practical validation.
