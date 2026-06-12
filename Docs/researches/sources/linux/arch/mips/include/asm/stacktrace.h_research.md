# Research: sources/linux/arch/mips/include/asm/stacktrace.h

## Purpose
Declares the MIPS stack unwinding interface and helper macros used by stack trace code. It bridges C-side unwind routines with assembler-level register store/load string fragments that match the active ABI width.

## Important APIs/Data Structures
Callable surface: `unwind_stack`, `unwind_stack_by_address`. Key structs: `struct task_struct`, `struct pt_regs`. Prominent macros/constants: `raw_show_trace`, `STR_PTR_LA`, `STR_LONG_S`, `STR_LONG_L`, `STR_LONGSIZE`, `STORE_ONE_REG`.

## Control Flow
There is no runtime logic in the header beyond macro expansion. Control flows through `unwind_stack()` or `unwind_stack_by_address()` implementations elsewhere, with `STORE_ONE_REG` and `STR_*` macros shaping how saved registers are emitted or interpreted.

## Dependencies
Direct dependencies: `asm/ptrace.h`, `asm/asm.h`, `linux/stringify.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by tracing, oops reporting, debugger support, and any code that wants to unwind a `task_struct` or a raw PC/SP pair. Depends on MIPS ptrace register layouts and assembler width macros.

## Risks
The main risk is ABI drift: if save-frame layouts or ptrace offsets change without updating these helpers, backtraces become misleading instead of obviously failing.

## Test/Build Signals
Build behavior depends on `CONFIG_KALLSYMS`. Extern or inline entry points exposed here include `unwind_stack`, `unwind_stack_by_address`.
