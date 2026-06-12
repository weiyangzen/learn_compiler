# Research: sources/llvm-project/libc/config/uefi/entrypoints.txt

## Purpose
Defines the minimal UEFI LLVM libc entrypoint surface.

## Important APIs/data structures
`TARGET_LIBC_ENTRYPOINTS` contains only `libc.src.errno.errno`; `TARGET_LIBM_ENTRYPOINTS` is empty; `TARGET_LLVMLIBC_ENTRYPOINTS` combines both.

## Control flow
CMake assigns the small fixed lists without conditionals.

## Dependencies
Depends on the errno implementation and UEFI config selecting compatible errno storage.

## Integration points
Pairs with UEFI headers and `config.json` to provide a minimal libc runtime in firmware applications.

## Risks
The API surface is intentionally tiny, so consumers cannot expect normal hosted libc behavior.

## Test/build signals
UEFI configure/build success and errno-specific tests are the direct validation points.
