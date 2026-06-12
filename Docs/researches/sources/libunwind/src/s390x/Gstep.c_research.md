# Research: sources/libunwind/src/s390x/Gstep.c

## Purpose
Implements S390X frame stepping. It prefers DWARF-based unwinding, but when metadata is missing it explicitly detects Linux signal trampolines and reconstructs the cursor from saved signal context rather than using a generic backchain heuristic.

## Important APIs/Data Structures
Main API is `unw_step(unw_cursor_t *cursor)`. Important helper is `s390x_handle_signal_frame()`, which rebuilds the cursor from saved signal-context structures.

## Control Flow
It optionally enables conservative validation, clears `sigcontext_format`, and tries `dwarf_step()`. If DWARF returns `-UNW_ENOINFO`, it temporarily enables validation, calls `unw_is_signal_frame()`, and if a signal trampoline is found it records the signal-frame kind and rebuilds the cursor from the saved signal context, remapping GPR/FPR/PSW locations and clearing proc-info validity. If not a signal frame, it terminates the unwind by setting IP to zero.

## Dependencies
Depends on `unwind_i.h`, `<signal.h>`, Linux signal-frame layouts, and the detector in `Gis_signal_frame.c`.

## Integration Points
Core stack-walking implementation for S390X. Resume, save-location, and proc-info queries all depend on the CFA/IP/register locations it computes.

## Risks
Main risks are Linux ABI assumptions and limited fallback coverage: non-signal frames without DWARF simply terminate the unwind.

## Test/Build Signals
Runtime signal should include ordinary DWARF frames and both S390X signal-return trampoline cases.
