# Research: sources/linux/arch/sparc/kernel/traps_32.c

## Purpose
This file implements the 32-bit SPARC trap and exception handlers in C. It diagnoses fatal kernel traps, converts user-mode faults into Linux signals, manages lazy FPU enable/save/restore behavior, handles floating-point exceptions and emulation, and verifies thread-info layout assumptions during trap initialization.

## Important APIs/data structures
- Fatal/debug helpers: `instruction_dump()`, `die_if_kernel()`, `do_BUG()`.
- Trap handlers: `do_hw_interrupt()`, `do_illegal_instruction()`, `do_priv_instruction()`, `do_memaccess_unaligned()`, `do_fpd_trap()`, `do_fpe_trap()`, `handle_tag_overflow()`, `handle_watchpoint()`, `handle_reg_access()`, `handle_cp_disabled()`, `handle_cp_exception()`, `handle_hw_divzero()`.
- Init hook: `trap_init()`.
- FPU state buffers: `init_fsr`, `init_fregs[]`, `fake_regs[]`, `fake_fsr`, `fake_queue[]`, `fake_depth`.
- Key state: `last_task_used_math` on !SMP, thread flags such as `TIF_USEDFPU` on SMP.

## Control flow
- Fatal kernel traps go through `die_if_kernel()`: print an ASCII-art banner and task info, dump registers, walk caller frames manually from the saved window chain, dump nearby instructions, taint the kernel, and terminate the task with a kernel/user-mode-sensitive signal.
- User-mode trap handlers generally test `PSR_PS`; kernel-mode faults escalate to `die_if_kernel()`, while user-mode faults send the appropriate `SIGILL`, `SIGBUS`, `SIGFPE`, `SIGEMT`, or `SIGTRAP`.
- `do_fpd_trap()` lazily enables the FPU, loads either initial or saved state, and marks math usage or thread ownership.
- `do_fpe_trap()` saves FPU state, optionally emulates unfinished/unimplemented FP operations via `do_mathemu()`, otherwise decodes FSR trap-type bits into Linux `SIGFPE` codes and signals the task.
- `trap_init()` verifies that assembly-consumed thread-info offsets still match the C structure and attaches the boot CPU to `init_mm`.

## Dependencies
- Generic signal, mm, debug, and export infrastructure.
- SPARC low-level trap entry code, FPU save/load helpers, and optional FP emulation.
- Thread-info offset constants shared with assembly.

## Integration points
- Called from assembly trap vectors in the SPARC 32-bit entry path.
- Cooperates with lazy FPU ownership logic and with `trap_init()`/SMP boot code that attaches CPUs to `init_mm`.
- Exports `do_BUG` when verbose bug support is enabled.

## Risks
- Trap behavior is architecture-critical; incorrect PSR-mode checks or signal mapping would mis-handle user faults or panic unnecessarily.
- FPU logic differs between SMP and non-SMP and depends on thread flag ownership semantics.
- `trap_init()` is a build/runtime consistency check between C and assembly; offset drift is fatal by design.

## Test/build signals
- Build signals include thread-info offset validation references and optional `CONFIG_DEBUG_BUGVERBOSE`.
- Runtime signals include coherent signal delivery for illegal instructions/FP traps, readable fatal trap dumps, and successful lazy FPU use.
- Any mismatch with assembly offsets causes an intentional linker/runtime failure path through `thread_info_offsets_are_bolixed_pete()`.
