# Research: sources/linux/arch/x86/lib/error-inject.c

## Purpose
Provides a tiny helper used by function error injection to redirect execution to an immediate-return stub.

## Important APIs/Data Structures
- Defines assembly function `just_return_func`.
- Exposes `override_function_with_return(struct pt_regs *regs)`, marked `NOKPROBE_SYMBOL`.

## Control Flow
- `override_function_with_return()` simply rewrites `regs->ip` to the address of `just_return_func`.
- When control resumes, the injected function body becomes a bare `ret`.

## Dependencies
- Includes linkage, error-injection, kprobes, and objtool headers.
- Built only when function error injection support is enabled.

## Integration Points
- Used by the kernel’s error-injection infrastructure on x86 to simulate a function returning immediately.
- `NOKPROBE_SYMBOL` prevents kprobe recursion on the redirection helper.

## Risks
- Direct instruction-pointer rewriting is architecture-sensitive and assumes callers prepare register/stack state consistent with a simple return.
- Misuse could skip required side effects or violate calling-context expectations.

## Test/Build Signals
- Included conditionally by `CONFIG_FUNCTION_ERROR_INJECTION`.
- Runtime validation comes from error-injection tests rather than standalone unit tests.
