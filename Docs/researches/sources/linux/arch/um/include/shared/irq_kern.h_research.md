# Research: sources/linux/arch/um/include/shared/irq_kern.h

## Purpose
- Declares the kernel-visible UML IRQ registration API, including the optional time-travel-aware request path.

## Important APIs/Data Structures
- Primary callable surface includes `um_request_irq_tt`, `um_irq_timetravel_handler_used`, `um_request_irq`, `um_free_irq`, `free_irqs`.
- Important constants/macros include `UM_IRQ_ALLOC`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `um_request_irq_tt`, `um_irq_timetravel_handler_used`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `linux/interrupt.h`, `linux/time-internal.h`, `asm/ptrace.h`, `irq_user.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `linux/interrupt.h`, `linux/time-internal.h`, `asm/ptrace.h`, `irq_user.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Because this is a shared UML header, dependency choices matter on both sides of the split architecture: host-side support code and kernel-side UML code must both be able to consume the contract.

## Integration Points
- The file is part of the ABI boundary between UML kernel code and the host-side support process, so both compile domains integrate through the same definitions.

## Risks
- Host resource management is a primary risk area here: short I/O, failed ioctls, or incomplete cleanup can leak descriptors or leave guest-visible state inconsistent.
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
