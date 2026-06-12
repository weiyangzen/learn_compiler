# Research: sources/libunwind/src/hppa/Gstep.c

## Purpose
Implements single-frame stepping for HPPA cursors, using DWARF first and frame-chain or signal-trampoline fallback when DWARF info is missing.

## Important APIs/Data Structures
Exports `unw_step(unw_cursor_t *cursor)`. It updates `struct cursor` fields including `dwarf.ip`, `dwarf.cfa`, `sigcontext_format`, `sigcontext_addr`, and register locations.

## Control Flow
The function first tries `dwarf_step()`. Non-`ENOINFO` failures are returned immediately. If unwind info is missing, it attempts fallback handling: on signal frames it computes the `ucontext`/`sigcontext` address using offsets from `offsets.h`, reads the interrupted IP from `IAOQ`, rewrites all preserved GPR/FPR locations to point into the signal context, and refreshes CFA from the saved SP. Otherwise it marks end-of-stack by zeroing the IP. Return value is `1` when a next frame exists and `0` at the end.

## Dependencies
Depends on `unwind_i.h`, `offsets.h`, `dwarf_step()`, and `unw_is_signal_frame()`.

## Integration Points
This is the core stack-walking primitive for HPPA. Higher-level APIs such as backtraces and proc-info queries build on it.

## Risks
Fallback unwinding is ABI-sensitive and only partially implemented for Linux signal frames. If both DWARF and fallback paths fail, unwinding terminates early.

## Test/Build Signals
Coverage should include DWARF-success cases, missing-unwind-info startup frames, and Linux signal-handler frames whose saved state is recovered through the fallback path.
