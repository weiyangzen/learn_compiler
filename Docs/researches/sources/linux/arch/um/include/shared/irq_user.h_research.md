# Research: sources/linux/arch/um/include/shared/irq_user.h

## Purpose
- Defines the shared UML host/kernel contract for `irq_user.h`, so both sides of the architecture can agree on ABI, helpers, or address-space conventions.

## Important APIs/Data Structures
- Key types include declared enums `um_irq_type`.
- Primary callable surface includes `sigio_handler`, `sigchld_handler`, `sigio_run_timetravel_handlers`, `free_irq_by_fd`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `sysdep/ptrace.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `sysdep/ptrace.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Because this is a shared UML header, dependency choices matter on both sides of the split architecture: host-side support code and kernel-side UML code must both be able to consume the contract.

## Integration Points
- The file is part of the ABI boundary between UML kernel code and the host-side support process, so both compile domains integrate through the same definitions.

## Risks
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
