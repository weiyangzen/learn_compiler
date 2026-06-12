# Research: sources/linux/arch/mips/include/asm/ptrace.h

## Purpose
This header defines the kernel-side MIPS trap-frame layout and the helper interfaces used by ptrace, syscall tracing, crash handling, and stack/register inspection.

## Important APIs/Data Structures
The key structure is `struct pt_regs`, which stores saved GPRs, status, HI/LO, fault and exception registers, and optional SmartMIPS or Octeon state. Important helpers include `kernel_stack_pointer`, `instruction_pointer_set`, `regs_get_register`, `regs_within_kernel_stack`, `regs_get_kernel_stack_nth`, `user_mode`, `regs_return_value`, `instruction_pointer`, `exception_ip`, `current_pt_regs`, `user_stack_pointer`, and `user_stack_pointer_set`. Externally implemented ptrace entry points include `ptrace_getregs`, `ptrace_setregs`, `ptrace_getfpregs`, `ptrace_setfpregs`, `ptrace_get_watch_regs`, and `ptrace_set_watch_regs`.

## Control Flow
The header’s runtime helpers mostly interpret trap frames. `instruction_pointer_set()` updates `cp0_epc` and clears the branch-delay flag, `regs_return_value()` converts syscall return conventions into a single signed result, and `die_if_kernel()` escalates fatal exceptions only for kernel-mode frames. `current_pt_regs()` reconstructs the current task’s trap-frame address from the current stack position and `THREAD_SIZE`.

## Dependencies
Dependencies include Linux types and linkage headers plus MIPS platform headers like `asm/isadep.h`, `asm/page.h`, `asm/thread_info.h`, and the user ABI definition from `uapi/asm/ptrace.h`.

## Integration Points
This header is shared by exception entry/exit code, ptrace implementations, tracing hooks, stack walkers, and fatal error handling. The comment about `regoffset_table[]` is an important integration warning: `struct pt_regs` layout and register-offset lookup tables must stay synchronized.

## Risks
Trap-frame layout drift is the primary risk. Any mismatch between exception-save assembly, ptrace offset tables, and helper assumptions can silently corrupt debugging and signal behavior. The `current_pt_regs()` stack arithmetic is also architecture-layout sensitive.

## Test/Build Signals
Build signals include successful use by both kernel C code and low-level exception machinery. Runtime signals would include correct ptrace register access, sane syscall tracing, accurate unwinding from exceptions, and correct handling of branch-delay-slot faults.
