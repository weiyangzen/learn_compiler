# Research: sources/linux/arch/m68k/kernel/traps.h

## Purpose
This header exposes low-level trap helper entry points used outside `traps.c`.

## Important APIs/data structures
It declares `buserr_c(struct frame *fp)`, `fpemu_signal(int signal, int code, void *addr)`, `fpsp040_die(void)`, and `set_esp0(unsigned long ssp)`.

## Control flow
There is no direct logic here. The declarations support dispatch from assembly stubs and from other low-level kernel paths that need trap-side helpers.

## Dependencies
It depends on `<linux/linkage.h>` and the architecture definition of `struct frame`.

## Integration points
`traps.c` implements the declared helpers. Signal and entry code depend on these symbols for fault delivery, stack-pointer updates, and FPU support-package fault handling.

## Risks
These are low-level trap ABI declarations. Signature drift would break assembly/C interoperability around exception delivery.

## Test/build signals
The main build signal is successful linkage from entry code into `traps.c`. Runtime validation is correct trap dispatch and helper behavior.
