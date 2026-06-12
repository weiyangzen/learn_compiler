# Research: sources/llvm-project/libc/config/linux/arm/entrypoints.txt

## Purpose
Defines the ARM Linux LLVM libc entrypoint inventory.

## Important APIs/data structures
The file sets libc, libm, and combined entrypoint lists. It includes ctype, errno, poll, string, strings, inttypes, stdbit, stdlib, external allocator/malloc entries, selected syscalls, wctype, search, setjmp, broad math/fenv/complex coverage, bfloat16 entries, and conditional experimental regex.

## Control flow
CMake groups entries by header family, leaves unavailable epoll wait variants commented, and conditionally appends regex when full build and experimental entrypoints are enabled.

## Dependencies
Depends on ARM-compatible source targets, syscall availability, fixed architecture ABI support, and math/fenv implementations.

## Integration points
Feeds final LLVM libc entrypoint aggregation for ARM Linux and pairs with ARM headers and config JSON.

## Risks
The file explicitly disables epoll wait syscalls on this platform, so enabling them without syscall support would break builds or runtime. ARM-specific string config favors conservative code paths.

## Test/build signals
ARM Linux full builds, syscall-target builds, and math/string tests are the primary validation signals.
