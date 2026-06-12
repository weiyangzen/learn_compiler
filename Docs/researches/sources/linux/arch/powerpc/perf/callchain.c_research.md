# Research: sources/linux/arch/powerpc/perf/callchain.c

## Purpose
Provides PowerPC perf callchain capture logic shared across 32-bit and 64-bit kernels. It walks kernel stacks directly and dispatches user stack walking to width-specific implementations.

## Important APIs/data structures
- `valid_next_sp()`: validates stack-frame transitions while allowing jumps between stack regions such as interrupt stacks.
- `perf_callchain_kernel()`: captures kernel callchains from `pt_regs`.
- `perf_callchain_user()`: stores the initial IP and then dispatches to `perf_callchain_user_32()` or `_64()`.
- Uses `struct perf_callchain_entry_ctx` to append IPs and context markers via `perf_callchain_store()` / `perf_callchain_store_context()`.

## Control flow
- Kernel callchain collection stores the sampled IP, validates the starting stack pointer, then iteratively follows saved frame pointers.
- If a frame looks like an interrupt frame, it switches to the saved `pt_regs`, records a context transition back to kernel context, and resumes from the interrupt frame’s saved NIP/LR.
- For normal frames it uses LR for the first non-current frame and the saved LR slot for later frames, filtering obviously bogus kernel addresses by replacing them with zero.
- User callchain collection stores the current IP, checks `current->mm`, then delegates to 32-bit or 64-bit unwinding based on `is_32bit_task()`.

## Dependencies
- Depends on PowerPC stack layout macros such as `STACK_FRAME_MIN_SIZE`, interrupt-frame markers, and `validate_sp()` helpers.
- Uses `perf_arch_instruction_pointer()` from the PMU core and the user-space helpers declared in `callchain.h`.

## Integration points
- Invoked by the perf sampling path when callchain capture is requested on PowerPC.
- Bridges perf core with `callchain_32.c` and `callchain_64.c` for user-space unwinding.
- Its kernel unwind behavior must match the stack frame conventions used by the PowerPC exception and interrupt entry code.

## Risks
- Stack unwinding depends on exact frame conventions and interrupt-frame markers; any ABI drift can produce truncated or misleading callchains.
- The code deliberately emits `0` for ambiguous early entries, which preserves position but shifts ambiguity handling into userspace tools.
- Because it runs in sampling contexts, invalid memory access must be avoided aggressively.

## Test/build signals
- This file is always part of the perf PowerPC build per the Makefile.
- Separation between shared logic and width-specific user walkers suggests build coverage on both PPC32 and PPC64 is important to prevent silent unwind regressions.
