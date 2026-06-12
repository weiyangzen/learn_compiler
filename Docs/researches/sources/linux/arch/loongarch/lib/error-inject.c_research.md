# Research: sources/linux/arch/loongarch/lib/error-inject.c

## Purpose
This file implements the LoongArch architecture hook needed by the generic function error-injection framework to force an instrumented function to return immediately.

## Important APIs/Data Structures
The only API is `override_function_with_return(struct pt_regs *regs)`, marked `NOKPROBE_SYMBOL`.

## Control Flow
The function simply sets the instruction pointer in the saved register frame to the link-register value (`regs->regs[1]`), effectively skipping to the caller return path.

## Dependencies
It depends on generic error-injection infrastructure, kprobes register layout knowledge, and the architecture helper `instruction_pointer_set()`.

## Integration Points
This hook is built only with `CONFIG_FUNCTION_ERROR_INJECTION` and is called by the generic fault-injection machinery when overriding selected functions on LoongArch.

## Risks
The implementation assumes register 1 always holds the architectural return address in the probed context. If probe context or calling conventions differ, forced returns would misdirect control flow.

## Test/Build Signals
Build signal is successful inclusion when function error injection is enabled. Runtime validation is correct forced-return behavior on a probed function without crashing the task.
