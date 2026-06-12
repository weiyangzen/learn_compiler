# Research: sources/linux/arch/riscv/lib/error-inject.c

## Purpose
Implements the architecture hook used by function error injection to skip a probed function and force an immediate return.

## Important APIs/data structures
- `override_function_with_return(struct pt_regs *regs)`.
- `instruction_pointer_set()` and `regs->ra`.

## Control flow
- The helper simply rewrites the saved instruction pointer to the return address, causing execution to resume as if the function returned immediately.

## Dependencies
- Generic error-injection and kprobes infrastructure.

## Integration points
- Built only under `CONFIG_FUNCTION_ERROR_INJECTION`.
- Used by the kernel’s fault-injection framework when it needs an architecture-specific “return now” primitive.

## Risks
- The implementation assumes standard call/return convention with a valid `ra`.
- Marked `NOKPROBE_SYMBOL`, which is necessary because probing the helper itself would be unsafe.

## Test/build signals
- Build signal is conditional object inclusion from the Makefile.
- Runtime signal is successful function error injection without recursive probe issues.
