# Research: sources/linux/arch/s390/lib/error-inject.c

## Purpose
This file provides the s390 architecture helper needed by the kernel’s function error-injection framework to force a probed function to return immediately.

## Important APIs/Data Structures
It defines a single function, `override_function_with_return(struct pt_regs *regs)`, and marks it `NOKPROBE_SYMBOL` so kprobes cannot instrument it recursively.

## Control Flow
The helper emulates a `br %r14` return by overwriting `regs->psw.addr` with the saved return address in `regs->gprs[14]`. The error-injection framework or kprobe machinery calls this after capturing entry registers for the target function.

## Dependencies
It depends on the s390 register frame layout in `struct pt_regs`, the generic error-injection infrastructure, and kprobe constraints around non-probeable helpers.

## Integration Points
The file is only built when `CONFIG_FUNCTION_ERROR_INJECTION` is enabled, and it plugs into generic kernel fault/error-injection mechanisms that need an arch-specific “skip to return” implementation.

## Risks
The logic is intentionally minimal, so the main risk is architecture register-layout drift. If the return convention changed, this helper would redirect execution incorrectly.

## Test/Build Signals
Build inclusion is gated by `CONFIG_FUNCTION_ERROR_INJECTION` in the local Makefile. Runtime confidence comes from function error-injection scenarios using kprobes on s390.
