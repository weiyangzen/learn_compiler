# Research: sources/linux/arch/sparc/kernel/wof.S

## Purpose
This is the SPARC32 window overflow trap handler. It allocates a new register window by spilling either to kernel stack, user stack, or a per-thread overflow buffer when the user stack is bad.

## Important APIs/Data Structures
- Main entry: `spill_window_entry`.
- Key branches: `spwin_exist_uwins`, `spwin_fromuser`, `spwin_user_stack_is_bolixed`, `spwin_bad_ustack_from_kernel`, and `spwin_srmmu_stackchk`.
- Patch labels `spnwin_patch1/2/3` and their 7-window variants let boot code specialize WIM rotation.
- Uses thread-info fields `TI_UWINMASK`, `TI_RWIN_SPTRS`, `TI_REG_WINDOW`, and `TI_W_SAVED`.

## Control Flow
- Entry computes the new `%wim` after the spill and loads the current thread pointer.
- If the trap came from kernel mode with no active user windows, it spills directly to kernel stack and returns quickly.
- If user windows are active, it updates `uwinmask`, switches to the window to be saved, and validates the user stack via `spwin_srmmu_stackchk`.
- Valid user stacks receive a direct `STORE_WINDOW(sp)` and return.
- Invalid user stacks split:
- From user mode, the handler builds a `pt_regs` frame and calls `window_overflow_fault`.
- From kernel mode, it saves the user window into the per-thread buffer and returns so the kernel keeps running.

## Dependencies
- Depends on SPARC32 WIM/PSR semantics, MMU no-fault probing, thread-info layout, and C helper `window_overflow_fault`.
- Uses many shared macros from `winmacro.h` and `asmmacro.h`.

## Integration Points
- Reached from `WINDOW_SPILL` trap vectors in `ttable_32.S`.
- Buffered windows are later consumed by `windows.c`.
- Architecture-specific stack probing is embedded here rather than centralized elsewhere.

## Risks
- This is latency-sensitive trap code with multiple privilege-mode paths; errors can deadlock or corrupt live windows.
- The no-fault MMU probing trick is deliberately fragile and hardware-specific.
- Boot-time patching for 7-window CPUs means the WIM rotation logic is not static.

## Test/Build Signals
- Presence of patch labels and SRMMU-specific probing code signals platform specialization.
- Link-time dependency on `window_overflow_fault` provides one explicit integration check.

