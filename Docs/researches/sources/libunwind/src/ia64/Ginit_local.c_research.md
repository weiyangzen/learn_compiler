# Research: sources/libunwind/src/ia64/Ginit_local.c

## Purpose
- This file implements `unw_init_local()` for IA-64, turning a captured local execution context into a libunwind cursor ready for stepping.
- It handles the architecture-specific extraction of the initial stack pointer and backing-store pointer from the supplied context before delegating to common cursor setup.

## Important APIs/Data Structures
- The exported API is `unw_init_local(unw_cursor_t *cursor, unw_context_t *uc)`.
- Key helpers are `set_as_arg()`, which chooses the stored context pointer layout, and `get_initial_stack_pointers()`, which derives `sp` and `bsp` from Linux or HP-UX context state.
- The file depends on `common_init()` from `init.h` to populate all cursor locations after the initial pointers are known.

## Control Flow
- In `UNW_REMOTE_ONLY` builds the function immediately returns `-UNW_EINVAL`, reflecting that no local cursor should be built there.
- Otherwise it lazily runs `tdep_init()`, sets the cursor's address space and `as_arg`, extracts `sp` and `bsp`, then calls `common_init()` to finish backend setup.
- On HP-UX it performs one extra `unw_step()` because `getcontext()` yields a context pointing at the syscall stub rather than the desired caller frame.

## Dependencies
- The file depends on `init.h`, `unwind_i.h`, and OS-specific context layouts such as Linux `uc_mcontext` or HP-UX register access paths.
- It also uses RSE helpers like `rse_skip_regs()` to convert saved backing-store state into the logical current `bsp`.

## Integration Points
- This is the normal entry point for local call-stack unwinding after `getcontext()`, signal handling, or other context-capture mechanisms on IA-64.
- Its output cursor is consumed immediately by `unw_step()`, register accessors, proc-info queries, and resume logic.

## Risks
- The initial `sp`/`bsp` derivation is OS-specific and architecture-sensitive; getting it wrong poisons every later save-location and step computation.
- The HP-UX post-step special case is easy to miss during maintenance because it looks like an optional quirk but actually adjusts the semantic starting frame.

## Test/Build Signals
- The main build signal is that the file compiles across the intended Linux and HP-UX configurations with the right context fields available.
- A runtime success signal is an immediately usable cursor whose first step produces a sensible caller frame instead of repeating the capture stub.
