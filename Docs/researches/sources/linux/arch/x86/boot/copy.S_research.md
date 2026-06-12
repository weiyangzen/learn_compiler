# Research: sources/linux/arch/x86/boot/copy.S

## Purpose
Provides tiny real-mode assembly implementations of memory copy/set helpers plus FS-segment copy shims. These are used by the 16-bit setup code before a normal C runtime or flat segments exist.

## Important APIs/Data Structures
- `memcpy` and `memset` use `rep movs`/`rep stos` sequences tuned for 16-bit callers passing 32-bit lengths in registers.
- `copy_from_fs` temporarily switches DS to FS before tail-calling `memcpy`.
- `copy_to_fs` temporarily switches ES to FS before tail-calling `memcpy`.

## Control Flow
Each helper saves the segment or index registers it mutates, performs a word-sized bulk copy or fill, handles trailing bytes, and returns with `retl` for the mixed-size calling convention used in setup code. The FS helpers only bracket a `memcpy` call with segment-register swaps, which keeps all actual byte movement in one implementation.

## Dependencies
Depends only on `linux/linkage.h` for symbol macros and on x86 real-mode segment semantics. Higher-level callers are in the setup/video code.

## Integration Points
Used by real-mode code such as video save/restore and BIOS-data copying where FS points at a different segment. It is the low-level data-movement substrate for several early setup helpers.

## Risks
Segment assumptions are strict: using these helpers with the wrong caller conventions or segment setup would silently copy from/to the wrong addresses. There is also no overlap handling beyond whatever the call sites guarantee.

## Test/Build Signals
Build signal is successful 16-bit assembly with exported symbol names expected by C code. Runtime signal is correct screen-buffer and BIOS-data copies during setup.
