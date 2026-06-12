# Research: sources/linux/arch/s390/kernel/rethook.h

## Purpose
This header exposes the s390 trampoline callback used by the architecture-specific rethook path.

## Important APIs/data structures
- Prototype: `unsigned long arch_rethook_trampoline_callback(struct pt_regs *regs);`

## Control flow
- The header itself contains no logic. It exists so assembly/C trampoline code can call back into the C helper implemented in `rethook.c`.

## Dependencies
- Requires `struct pt_regs` visibility from the includer context.

## Integration points
- Included by local rethook/trampoline code in the s390 kernel tree.

## Risks
- Minimal header, but signature drift between this declaration and the trampoline implementation/call site would break return-hook control flow.

## Test/build signals
- Build signal is successful compilation/linkage of the trampoline path using this prototype.
