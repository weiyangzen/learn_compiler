# Research: sources/libunwind/src/ia64/Gresume.c

## Purpose
- This file implements IA-64 `unw_resume()`, including both the local fast path that resumes directly from a cursor and the remote path that copies cursor state back into a target address space first.
- It is the high-level resume orchestrator that prepares architectural state for `Ginstall_cursor.S` or for the target address-space resume callback.

## Important APIs/Data Structures
- Key functions are `ia64_local_resume()`, the internal `local_resume()`, `remote_install_cursor()`, and the public `unw_resume()`.
- Important data pieces are the synthesized primary UNaT value, the `extra` register block used by the assembly installer, and the dirty RBS partition returned by `rbs_cover_and_flush()`.

## Control Flow
- The local Linux path first ensures proc-info is current, gathers preserved register values and NaT bits, then either patches a signal context in place or prepares a non-signal `extra` block and dirty RBS state before calling `ia64_install_cursor()`.
- The HP-UX local path is simpler and delegates to `setcontext(c->as_arg)` after the cursor has been prepared.
- For non-local builds, `remote_install_cursor()` either rewrites register locations to memory-backed ones for the local address space or iterates over every register, reading from the cursor and writing through remote accessors before invoking `as->acc.resume()`.

## Dependencies
- The file depends on `unwind_i.h`, `offsets.h`, register-access helpers from `Gregs.c`, RBS helpers from `Grbs.c`, and the low-level installer in `Ginstall_cursor.S`.
- It also depends on cursor proc-info fields such as `pi.gp`, exception arguments, and signal-context metadata set by earlier stepping logic.

## Integration Points
- This file is the public resume endpoint used after unwinding to a target frame, so it integrates with almost every earlier backend layer that populates the cursor.
- The assembly installer and address-space resume callbacks both rely on the careful state preparation done here rather than re-deriving architectural details themselves.

## Risks
- Resume is the highest-stakes path in the backend because any mismatch between cursor state, NaT bits, dirty RBS contents, and the low-level installer can jump into corrupted execution.
- Signal-frame resume is especially delicate because it must restore scratch state and signal masks rather than only preserved registers.

## Test/Build Signals
- A practical runtime signal is that both normal and signal-interrupted frames can resume correctly, with exception arguments and preserved state restored as expected.
- The file has no standalone test harness; successful end-to-end resume scenarios are the only meaningful verification.
