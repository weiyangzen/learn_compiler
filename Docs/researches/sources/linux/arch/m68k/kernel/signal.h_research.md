# Research: sources/linux/arch/m68k/kernel/signal.h

## Purpose
This header publishes the low-level m68k signal/resume entry points that are invoked from assembly or syscall/trap return paths.

## Important APIs/data structures
It declares `do_notify_resume()`, `do_sigreturn()`, and `do_rt_sigreturn()`, each operating on `struct pt_regs` and, for the return paths, `struct switch_stack`.

## Control flow
There is no executable logic in the header. The declared functions are called when returning toward userspace to process pending signals or unwind a user-installed signal frame.

## Dependencies
It depends on `<linux/linkage.h>` and on forward declarations of the architecture register and switch-stack structures.

## Integration points
`signal.c` provides the implementations. Entry/return assembly and trap handling code use these declarations to hand control into the C signal machinery.

## Risks
These declarations form part of the trap-return ABI. Signature drift or structure-layout mismatches would directly break userspace return paths.

## Test/build signals
Build success and successful linkage to `signal.c` are the immediate signals. Runtime validation comes from normal signal delivery and return behavior.
