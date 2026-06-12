# Research: sources/libunwind/src/hppa/Gis_signal_frame.c

## Purpose
Detects whether the current HPPA cursor points at a Linux signal trampoline frame.

## Important APIs/Data Structures
Exports `unw_is_signal_frame(unw_cursor_t *cursor)`. It reads instruction words at `c->dwarf.ip` through the address-space `access_mem` callback.

## Control Flow
On Linux it fetches four consecutive words and compares them against the expected `rt_sigreturn` trampoline instruction sequence, accepting two variants for the first instruction depending on whether a syscall was interrupted. It returns the boolean match result or a negative accessor error.

## Dependencies
Depends on `unwind_i.h`, the generic accessor interface, and Linux HPPA signal-trampoline encoding knowledge.

## Integration Points
Called by `Gstep.c` when DWARF stepping fails, enabling signal-frame fallback unwinding and later resume via `sigreturn`.

## Risks
The detection is a hard-coded instruction pattern and therefore kernel-ABI specific. If the trampoline sequence changes, signal frames stop being recognized.

## Test/Build Signals
Runtime validation should include actual HPPA Linux signal handlers and negative cases on ordinary code addresses.
