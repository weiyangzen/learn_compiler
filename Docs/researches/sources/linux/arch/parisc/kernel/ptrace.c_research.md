# Research: sources/linux/arch/parisc/kernel/ptrace.c

## Purpose
Implements PARISC ptrace, regset export, single-step control, and syscall trace entry/exit hooks for native and compat tasks.

## Important APIs/Data Structures
- Functions: `ptrace_disable()`, `user_disable_single_step()`, `user_enable_single_step()`, `user_enable_block_step()`, `translate_usr_offset()`, `do_syscall_trace_enter()`, `do_syscall_trace_exit()`, `get_reg()`, `set_reg()`, `regs_query_register_offset()`, `regs_within_kernel_stack()`, `regs_get_kernel_stack_nth()`.
- Key data structures: `enum parisc_regset`, `struct membuf`, `struct pt_regs`, `struct pt_regs_offset`.
- Notable macros/constants: `USER_PSW_BITS`, `CREATE_TRACE_POINTS`, `RI`, `REG_OFFSET_NAME`, `REG_OFFSET_INDEX`, `REG_OFFSET_END`.

## Control Flow
Classical ptrace requests validate offsets and register classes before reading or mutating `task_regs()`. Regset requests route through generic copy helpers. Syscall-entry tracing reports to ptrace first, then seccomp, tracepoints, and audit; syscall-exit tracing mirrors that ordering on the way out.

## Dependencies
- Direct header dependencies include `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/mm.h>`, `<linux/smp.h>`, `<linux/elf.h>`, `<linux/errno.h>`, `<linux/ptrace.h>`, `<linux/user.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- The file itself documents that some USER-area writes are later ignored by assembly restore paths, so debugger writes are not always the exact resume state.
- Compat offset translation is tightly coupled to the exact 64-bit `struct pt_regs` packing.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `USER_PSW_BITS`, `CREATE_TRACE_POINTS`, `RI`, `REG_OFFSET_NAME`, `REG_OFFSET_INDEX`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
