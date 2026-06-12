# Research: sources/llvm-project/libc/config/windows/entrypoints.txt

## Purpose
Defines the Windows LLVM libc entrypoint surface.

## Important APIs/data structures
The file sets libc, libm, and combined entrypoint lists. It includes ctype, string, malloc-dependent string duplication, strings, inttypes, stdlib and allocator entrypoints, errno, time, getentropy, wctype, fenv, broad math coverage, and bfloat16 math entries.

## Control flow
CMake assigns grouped lists and combines libc and libm at the end. There are no visible conditionals in the file.

## Dependencies
Depends on Windows-compatible implementations of the selected source targets and on printf config disabling wide formatting where relevant.

## Integration points
Drives symbol selection for Windows LLVM libc builds and pairs with Windows public headers and config JSON.

## Risks
The selected API surface is smaller than Linux and excludes many POSIX/syscall areas. Allocator and getentropy support must map correctly to Windows platform facilities.

## Test/build signals
Windows target builds, math/fenv tests, allocator tests, and stdlib/string tests validate the inventory.
