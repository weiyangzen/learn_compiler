# Research: sources/linux/arch/arm/kernel/reboot.h

## Purpose
This header exposes internal ARM reboot helpers shared across kernel files.

## Important APIs/data structures
- `call_with_stack(void (*fn)(void *), void *arg, void *sp)`: assembly helper for invoking code on a replacement stack.
- `_soft_restart(unsigned long addr, bool disable_l2)`: low-level reset helper implemented in `reboot.c`.

## Control flow
There is no executable logic here. The header exists to share prototypes so other ARM kernel files can reason about stack-switching or soft-restart behavior without duplicating declarations.

## Dependencies
- Depends on C type availability for `bool`.
- Backed by implementations in ARM reboot/assembly code.

## Integration points
- Included by `reboot.c`.
- Included by `stacktrace.c`, which special-cases `call_with_stack()` when validating frame-pointer transitions across stacks.

## Risks
- Prototype drift would be dangerous because both exported routines are low-level and ABI-sensitive.

## Test/build signals
- Build signal is straightforward: any signature mismatch or missing implementation will break compilation or linkage.
