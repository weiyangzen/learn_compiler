# Research: sources/linux/arch/powerpc/math-emu/lfd.c

## Purpose
Loads a raw double value from user memory into the destination emulated FPR image.

## Important APIs/Data Structures
`lfd(void *frD, void *ea)` is the only API. The important operation is `copy_from_user(frD, ea, sizeof(double))`.

## Control Flow
The helper performs a user copy, returns `-EFAULT` on failure, and otherwise leaves the destination bits exactly as loaded.

## Dependencies
Depends on uaccess and the dispatcher-provided effective address.

## Integration Points
Reached from `math.c` for `LFD` and its indexed/update forms.

## Risks
This helper intentionally does no canonicalization, so it preserves any bit pattern the architecture allows. Fault handling correctness is entirely delegated to `copy_from_user`.

## Test/Build Signals
Built only in full emulation mode.
