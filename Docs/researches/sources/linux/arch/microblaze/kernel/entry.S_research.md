# Research: sources/linux/arch/microblaze/kernel/entry.S

## Purpose
Implements the main MicroBlaze low-level entry/exit paths for syscalls, traps, interrupts, context switching, and debug/reset manager hooks.

## Important APIs/Data Structures
Defines major entry points such as `_user_exception`, `ret_from_trap`, `ret_from_fork`, `full_exception_trap`, `unaligned_data_trap`, `page_fault_data_trap`, `page_fault_instr_trap`, `_interrupt`, `_debug_exception`, `_switch_to`, and `_reset`. It includes the generated syscall dispatch table via `syscall_table.S` and publishes `microblaze_trap_handlers` metadata used by the unwinder.

## Control Flow
The file saves register state into `pt_regs`, switches between kernel/user mode bookkeeping, masks or unmasks interrupt/exception bits through macros chosen by `CONFIG_XILINX_MICROBLAZE0_USE_MSR_INSTR`, dispatches to C helpers for page faults, syscall tracing, signal return, and IRQ handling, then restores state on the way back out. It also contains special manager/reset/debug paths and the `_switch_to` context-switch assembly that cooperates with `process.c`.

## Dependencies
Depends on register-layout offsets, exception definitions, syscall numbers, thread-info layout, MMU constants, and several C helpers declared in the included headers.

## Integration Points
This is the central bridge between hardware events and C code in `irq.c`, `signal.c`, `ptrace.c`, `exceptions.c`, `fault.c`, and process switching logic.

## Risks
This is highly stateful code with many mode/flag transitions. Any mismatch with `pt_regs` layout, MSR semantics, or syscall-table generation would fail catastrophically at runtime.

## Test/Build Signals
Build signals are the inclusion of `syscall_table.S` and the generated trap-handler table. Runtime signals are successful syscall, interrupt, and exception delivery.
