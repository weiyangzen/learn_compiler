# Research: sources/linux/arch/sparc/kernel/wuf.S

## Purpose
This is the SPARC32 window underflow trap handler. It restores a previously spilled register window from kernel or user stack and escalates to C code when the user stack is invalid.

## Important APIs/Data Structures
- Main entry: `fill_window_entry`.
- Key paths: `fwin_from_kernel`, `fwin_from_user`, `fwin_user_stack_is_bolixed`, `fwin_user_stack_is_ok`, `fwin_user_finish_up`, and `srmmu_fwin_stackchk`.
- Patch labels `fnwin_patch1/2` and 7-window variants rotate `%wim`.
- Uses thread-info state such as `TI_UWINMASK` and `TI_W_SAVED` when recovering from bad user stacks.

## Control Flow
- Entry computes the post-fill `%wim` and invalidates the next window.
- Kernel-origin underflows simply restore to the target window, load it from stack, rotate back to trap window, and return.
- User-origin underflows branch to `srmmu_fwin_stackchk`, which probes user readability using MMU no-fault mode.
- If the user stack is valid, the window is loaded and execution returns.
- If the user stack is bogus, the handler fabricates a trap frame, resets window bookkeeping, enables traps, and calls `window_underflow_fault`.

## Dependencies
- Depends on SPARC32 `%wim/%psr` behavior, MMU probing registers, shared window macros, and `window_underflow_fault`.
- Uses thread-info and trap-frame layout constants.

## Integration Points
- Reached from `WINDOW_FILL` trap vectors in `ttable_32.S`.
- Cooperates with `wof.S` and `windows.c` to keep software and hardware register-window state coherent.

## Risks
- The handler runs in an invalid window during part of its execution, which makes register usage constraints unusually strict.
- Bad-stack recovery rewrites user-window bookkeeping manually; mistakes can desynchronize subsequent spills/fills.

## Test/Build Signals
- Like `wof.S`, this file includes 7-window patch hooks and SRMMU-specific no-fault probing.
- Link-time integration with `window_underflow_fault` is the clearest external check.

