# Research: sources/linux/arch/x86/include/asm/unwind_user.h

## Purpose
Adds x86-specific helpers for unwinding user-space stacks, mainly around word-size selection and frame-pointer based function-entry handling.

## Important APIs/Data Structures
The main helper under `CONFIG_UNWIND_USER` is `unwind_user_word_size(struct pt_regs *regs)`, which returns `0`, `4`, or `8` depending on VM86 and 32/64-bit user mode. Under `CONFIG_HAVE_UNWIND_USER_FP`, the macros `ARCH_INIT_USER_FP_FRAME(ws)` and `ARCH_INIT_USER_FP_ENTRY_FRAME(ws)` seed generic user-FP unwinder state, and `unwind_user_at_function_start()` detects uprobe-trapped function entries.

## Control Flow
User-unwind code first calls `unwind_user_word_size()` to decide whether stack words are valid and what width to use. Frame-pointer unwinders then initialize CFA/RA/FP offsets with the architecture macros and may treat uprobe function-entry frames specially if `is_uprobe_at_func_entry(regs)` reports true.

## Dependencies
It depends on `asm/ptrace.h` and `asm/uprobes.h` when user unwinding is enabled. Behavior is controlled by `CONFIG_UNWIND_USER` and `CONFIG_HAVE_UNWIND_USER_FP`.

## Integration Points
The header bridges generic user-unwinding code with x86 execution modes and uprobe semantics. It is particularly relevant for mixed 32/64-bit userspace and for perf/debugger tooling that unwinds through uprobes.

## Risks
Returning `0` for VM86 stacks is a deliberate refusal to unwind an unsupported format, so callers must handle that case cleanly. Incorrect function-entry detection around uprobes would shift CFA assumptions and corrupt user call chains.

## Test/Build Signals
Build signals are the user-unwind configs. Runtime validation comes from correct unwinding of 32-bit compat tasks, 64-bit tasks, rejection of VM86 stacks, and stable frame-pointer call chains at uprobe-instrumented function entries.
