# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors_vfork_arm.inc.S

## Purpose
This file implements the Linux ARM `vfork` interceptor wrapper for 32-bit ARM targets. Like the other `vfork` stubs, it avoids keeping the real return address only on the user stack.

## Important APIs/Data Structures
It uses `COMMON_INTERCEPTOR_SPILL_AREA`, the real-target symbol `_ZN14__interception10real_vforkE`, a literal-pool entry for PIC addressing, and `COMMON_INTERCEPTOR_HANDLE_VFORK` for parent-side cleanup.

## Control Flow
The wrapper pushes `{r4, lr}`, asks `COMMON_INTERCEPTOR_SPILL_AREA` for the storage slot, writes `lr` there, and then calls the real `vfork` through a position-independent literal load. It preserves the return value across the parent-path callback, calls the handler only when `r0 != 0`, reloads `lr` from the spill area, and returns by moving `pc, lr`.

## Dependencies
It depends on Linux ARM, `sanitizer_asm.h`, and the interception macros that provide wrapper naming and the parent handler symbol.

## Integration Points
The sanitizer runtime links this in as the ARM-specific `vfork` interceptor and expects the shared parent handler to clear any stack-based shadow state after the parent resumes.

## Risks
The code is fragile around ARM calling-convention details and PIC addressing through the literal pool. Because `vfork` returns twice, any hidden frame state or missed register preservation would surface as hard-to-debug corruption only after control returns to user code.

## Test/Build Signals
It is built only for `__arm__` on Linux and advertises itself through the generated wrapper/trampoline aliases. There is no local self-check beyond successful assembly and link.
