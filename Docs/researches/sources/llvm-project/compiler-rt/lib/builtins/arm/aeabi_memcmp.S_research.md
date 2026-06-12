# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_memcmp.S

## Purpose
Implements ARM EABI memory compare wrapper.

## Important APIs/Data Structures
Exports `__aeabi_memcmp` plus aliases `__aeabi_memcmp4` and `__aeabi_memcmp8`.

## Control Flow
Branches directly to `memcmp` except Thumb1, which saves a frame register/link register around a call.

## Dependencies
Includes `../assembly.h`; depends on libc `memcmp`.

## Integration Points
ABI shim for compiler-generated calls with alignment-qualified variants.

## Risks
Tail branch assumes compatible argument and return conventions with `memcmp`.

## Test/Build Signals
Link tests must ensure aliases resolve and libc `memcmp` is available.
