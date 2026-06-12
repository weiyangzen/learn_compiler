# Research: sources/linux/arch/alpha/lib/ev6-stxcpy.S

## Purpose
Implements the internal EV6 string-copy worker `__stxcpy`, used by Alpha string functions such as `strcpy`, `stpcpy`, and `strcat`.

## Important APIs/Data Structures
- Entry points: `stxcpy_aligned` and global `__stxcpy`.
- Output contract: returns with `t12` containing a one-bit mask for the terminating byte and `a0` pointing at the last word written.
- Major control labels: `$a_loop`, `$a_eos`, `$u_head`, `$u_loop`, `$u_eos`, `$u_late_head_exit`, `$u_final`, `$unaligned`.

## Control Flow
`__stxcpy` first checks whether source and destination are co-aligned. If so, it can branch into `stxcpy_aligned`, which copies word-by-word, uses `cmpbge` to detect a zero byte, and performs a final masked store around the terminator. If not co-aligned, it enters a more complex path that assembles aligned destination words from overlapping unaligned source words while still guaranteeing minimal safe reads and exact termination handling.

## Dependencies
- Alpha register definitions from `asm/regdef.h`.
- Higher-level string routines that rely on this special calling convention instead of normal C return semantics.

## Integration Points
- Internal helper for Alpha string routines rather than a direct generic-lib export.
- The calling convention is designed so wrappers like `strcpy`/`stpcpy` can derive their own return values efficiently.

## Risks
- Nonstandard calling convention and return-state contract make this routine easy to misuse outside its intended wrappers.
- Correctness depends on precise terminator detection without overreading or overwriting past the NUL byte.
- The unaligned path is especially complex and hardware-tuned.

## Test/Build Signals
- Build success requires assembly/linkage with the string wrapper code that references `__stxcpy`.
- Runtime validation is correct copying and terminator placement for aligned and unaligned source/destination pairs.
