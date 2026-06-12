# Research: sources/linux/arch/powerpc/platforms/8xx/machine_check.c

## Purpose
`sources/linux/arch/powerpc/platforms/8xx/machine_check.c` is a small machine-check handler specialized for MPC8xx systems. It decodes whether the fault was instruction-fetch or data-access related and decides whether the trap can be converted into a recoverable `SIGBUS` flow when PCI support is enabled.

## Important APIs/Data Structures
Key entry points are `machine_check_8xx`. Important local data structures include `pt_regs`. Direct header coupling is visible through includes such as `linux/kernel.h`, `linux/printk.h`, `linux/ptrace.h`, `asm/reg.h`.

## Control Flow
The file only executes on a machine-check exception. The handler reads SRR1/MSR context from `pt_regs`, prints whether the failure was fetch or data-access related, and on PCI builds redirects the fault into the generic bad-page-fault path so callers can receive `SIGBUS` rather than a hard stop.

## Dependencies
Compile-time dependencies include `linux/kernel.h`, `linux/printk.h`, `linux/ptrace.h`, `asm/reg.h`. Visible config gates include `CONFIG_PCI`.

## Integration Points
Integration is visible through init hooks  and exported interfaces .

## Risks
The obvious risk is under-reporting or misclassifying hardware faults. This handler is intentionally narrow, so boards that rely on different recovery semantics could still panic or silently continue after corruption.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_PCI`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
