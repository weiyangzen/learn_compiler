# Research: sources/linux/arch/m68k/68000/entry.S

## Purpose
Implements non-MMU 68000 low-level entry paths for syscalls, exceptions, IRQ dispatch, and context switching. This is the assembler boundary between hardware stack frames and generic kernel code.

## Important APIs/Data Structures
Uses `SAVE_ALL_SYS`, `SAVE_ALL_INT`, `RESTORE_ALL`, `SAVE_SWITCH_STACK`, `thread_info` flags, pt-reg offsets such as `PT_OFF_D0`, and exported labels `system_call`, `ret_from_exception`, `resume`, `bad_interrupt`, and `inthandler1..7`.

## Control Flow
`system_call` saves state, records `esp0`, checks syscall tracing, dispatches through `sys_call_table`, stores the return value, and falls into `ret_from_exception`. User returns re-enable interrupts, inspect thread flags, reschedule or notify signals, then restore state. IRQ stubs save registers, synthesize vector/IRQ numbers, call `process_int`, and return through the same exit path. `resume` saves the old task kernel/user stacks and restores the new task context.

## Dependencies
Depends on m68k asm headers for offsets and trap layout, `sys_call_table`, `set_esp0`, `syscall_trace_enter/leave`, `do_notify_resume`, `process_int`, and scheduler task-thread layout.

## Integration Points
Paired with `ints.c`, which installs these entry symbols into vector slots. Generic scheduler code uses `resume`. Syscall tracing and signal handling connect to common kernel code.

## Risks
Any offset mismatch with C-visible register layouts will corrupt returns. Interrupt enabling is carefully delayed to avoid kernel stack overflow under nested interrupts. Hard-coded IRQ/vector numbers mean board assumptions must stay aligned with the DragonBall interrupt controller setup.

## Test/Build Signals
Built via `arch/m68k/68000/Makefile` as `entry.o` when `CONFIG_M68000` is enabled through `arch/m68k/Kbuild`. No file-local tests exist; validation is boot, syscall, interrupt, and context-switch survival on non-MMU 68000 targets.
