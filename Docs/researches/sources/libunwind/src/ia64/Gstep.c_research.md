# Research: sources/libunwind/src/ia64/Gstep.c

## Purpose
- This file implements IA-64 `unw_step()`, advancing a cursor to its caller by combining save-location discovery with frame-state updates and special handling for signal or interruption frames.
- It is the main high-level stepping routine for the backend.

## Important APIs/Data Structures
- The public API is `unw_step(unw_cursor_t *cursor)`.
- Important helpers are `linux_sigtramp()`, `linux_interrupt()`, `hpux_sigtramp()`, `check_rbs_switch()`, and `update_frame_state()`.
- Key cursor fields manipulated here include `ip`, `sp`, `psp`, `bsp`, `cfm`, `ec_loc`, `sigcontext_addr`, `sigcontext_off`, `abi_marker`, and `pi_valid`.

## Control Flow
- `unw_step()` first calls `ia64_find_save_locs()` to populate save locations, then `update_frame_state()` to transform those locations into the next frame's logical state.
- `update_frame_state()` validates the new IP, refreshes CFM and EC save locations, handles ABI-marked Linux or HP-UX signal/interruption frames, checks for register-backing-store switches, rewinds `bsp` by the frame size, and restores predicates.
- The function returns `1` when a caller frame remains, `0` when the frame chain ends with `ip == 0`, and negative libunwind errors for malformed or unsupported frames.

## Dependencies
- The file depends on `offsets.h`, `unwind_i.h`, save-location discovery from `Gscript.c`, register access from `Gregs.c`, and RBS helpers from `Grbs.c`.
- It also depends on ABI-marker conventions established by the parser, because special frame handling is keyed entirely off those markers.

## Integration Points
- This is the central traversal routine exposed to libunwind users and used internally by local cursor adjustment paths such as HP-UX context initialization.
- It integrates with register access, proc-info parsing, script caching, and resume preparation because all later cursor operations assume `unw_step()` has maintained coherent frame state.

## Risks
- Signal and interruption handling is architecture- and OS-specific, so mistakes in those branches can break exactly the frames that are hardest to debug manually.
- The stop conditions are defensive but subtle; if `ip`, `sp`, and `bsp` fail to change, the function returns `-UNW_EBADFRAME` to avoid infinite unwinding loops.

## Test/Build Signals
- Runtime success signals are consistent caller traversal, correct transition through signal frames, and clean termination at the top of the frame chain.
- There are no file-local tests; step correctness is validated only through end-to-end unwind behavior.
