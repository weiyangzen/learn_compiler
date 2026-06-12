# Research: sources/linux/arch/loongarch/include/asm/ptrace.h

## Purpose
Defines the in-kernel trap frame layout (`struct pt_regs`) plus register/stack inspection helpers used by syscall entry, exception handling, ptrace, unwinding, and debuggers.

## Important APIs/Data Structures
Key types: `defines`, `pt_regs`, `task_struct`. Notable macros/constants: `MAX_REG_OFFSET`, `NR_REG_ARGUMENTS`, `user_mode`, `instruction_pointer`, `profile_pc`, `current_pt_regs`, `arch_has_single_step`. Key entry points: `regs_query_register_offset`, `regs_get_register`, `regs_get_kernel_stack_nth`, `die`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `regs_query_register_offset`, `regs_get_register`, `regs_get_kernel_stack_nth`, `die`. Behavior changes materially under configuration guards such as `CONFIG_HAVE_HW_BREAKPOINT`.

## Dependencies
Direct dependencies visible in this file include `asm/page.h`, `asm/irqflags.h`, `asm/thread_info.h`, `uapi/asm/ptrace.h`. Important configuration gates are `CONFIG_HAVE_HW_BREAKPOINT`.

## Integration Points
It forms part of the debugger/syscall/signal ABI seam, so ptrace, audit, seccomp, signal delivery, and low-level debuggers depend on it.

## Risks
This code is tightly ABI-coupled: register-save order, offsets, and unwind metadata must stay synchronized with C-visible layouts and tooling expectations. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_HAVE_HW_BREAKPOINT`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct. ABI and fault-path testing matter more than unit tests because correctness depends on exact register layouts and exception recovery behavior.
