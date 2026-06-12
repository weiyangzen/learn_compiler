# Research: sources/linux/arch/powerpc/math-emu/stfd.c

## Purpose
Stores the raw 64-bit FPR image of a double operand back to user memory.

## Important APIs/Data Structures
`stfd(void *frS, void *ea)` simply wraps `copy_to_user(ea, frS, sizeof(double))`.

## Control Flow
Control flow is direct: copy to user memory, return `-EFAULT` on failure, else return 0.

## Dependencies
Depends on uaccess and on the surrounding dispatcher to have already located the right source register image.

## Integration Points
Reached from `math.c` for `STFD` forms.

## Risks
The helper performs a raw bit copy, so it assumes the FPR image already contains the exact architected store format. There is no exception gating or rounding in this path.

## Test/Build Signals
Built only in full emulation mode.
