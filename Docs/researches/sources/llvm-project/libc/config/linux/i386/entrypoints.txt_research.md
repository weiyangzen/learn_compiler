# Research: sources/llvm-project/libc/config/linux/i386/entrypoints.txt

## Purpose
Defines the minimal i386 Linux LLVM libc entrypoint inventory.

## Important APIs/data structures
`TARGET_LIBC_ENTRYPOINTS` contains only `libc.src.errno.errno`; `TARGET_LIBM_ENTRYPOINTS` is an empty string; `TARGET_LLVMLIBC_ENTRYPOINTS` combines them.

## Control flow
CMake assigns a tiny fixed set with no conditionals.

## Dependencies
Depends only on the errno source target for libc entrypoint selection.

## Integration points
This target configuration provides a skeletal i386 Linux build surface and pairs with the small i386 header list.

## Risks
The surface is far smaller than other Linux architectures, so consumers cannot assume i386 parity. The empty libm string form differs from empty-list style used elsewhere but is valid CMake usage.

## Test/build signals
Configure/build should resolve `libc.src.errno.errno`; any broader i386 libc tests are outside this file's selected surface.
