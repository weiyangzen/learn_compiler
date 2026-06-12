# Research: sources/linux/arch/powerpc/lib/error-inject.c

## Purpose
This file provides the PowerPC architecture hook used by the kernel's function error-injection framework to force a probed function to return immediately.

## Important APIs/Data Structures
The only API is `override_function_with_return(struct pt_regs *regs)`. It operates on the architecture `pt_regs` structure and uses `regs_set_return_ip()` to redirect execution to the saved link register target.

## Control Flow
The function is intentionally minimal: it treats the captured register state as if the current function had executed a `blr`, and it replaces the return instruction pointer with `regs->link`. The symbol is marked `NOKPROBE_SYMBOL`, preventing recursive probing of the override helper itself.

## Dependencies
It depends on `linux/error-injection.h`, kprobes support, uaccess headers for the register helpers, and the PowerPC convention that LR holds the return address.

## Integration Points
The object is built only when `CONFIG_FUNCTION_ERROR_INJECTION` is enabled, making it an architecture adapter for the generic kernel error-injection subsystem.

## Risks
The comment explicitly assumes there is no 32-bit-userspace-on-64-bit-kernel complication to worry about here. If the register layout or return-address convention were misinterpreted, the injected function would resume at the wrong location.

## Test/Build Signals
The file is tiny and config-gated. Its main build signal is makefile inclusion behind `CONFIG_FUNCTION_ERROR_INJECTION`, and its main runtime signal is the `NOKPROBE_SYMBOL` annotation.
