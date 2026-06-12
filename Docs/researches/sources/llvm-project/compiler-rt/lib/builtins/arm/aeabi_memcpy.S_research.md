# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_memcpy.S

## Purpose
Implements ARM EABI memory copy wrapper.

## Important APIs/Data Structures
Exports `__aeabi_memcpy` plus aliases `__aeabi_memcpy4` and `__aeabi_memcpy8`.

## Control Flow
Tail-branches to `memcpy` on non-Thumb1; Thumb1 calls and returns through saved link register.

## Dependencies
Includes `../assembly.h`; depends on libc `memcpy`; may emit BTI landing.

## Integration Points
ABI entry for compiler-generated aligned and unaligned copy helper calls.

## Risks
`memcpy` overlap restrictions still apply; `memmove` has a separate helper.

## Test/Build Signals
Verify symbol aliases and correct linkage for Thumb1 and BTI builds.
