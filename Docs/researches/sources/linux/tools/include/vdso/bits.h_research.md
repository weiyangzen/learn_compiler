# Research: sources/linux/tools/include/vdso/bits.h

## Purpose
This header provides a small VDSO helper macro for constructing bit masks.

## Important APIs/Data Structures
`BIT(nr)` expands to `UL(1) << (nr)`, using the `UL()` constant helper.

## Control Flow
There is no runtime control flow; it is a compile-time macro helper.

## Dependencies
It includes `<vdso/const.h>` for `UL()`.

## Integration Points
It is used by VDSO and tools headers that need kernel-style bit constants without depending on larger kernel header stacks.

## Risks
Callers must avoid shift counts outside the width of `unsigned long`. Since this is a macro, arguments with side effects would be evaluated once but should still be avoided for readability.

## Test/Build Signals
Build validation is sufficient for syntax. Unit-style compile checks can verify expected constant values on 32-bit and 64-bit targets.
