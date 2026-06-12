# Research: sources/linux/arch/sh/boards/mach-sdk7786/nmi.c

## Purpose
This file configures which board source drives the non-maskable interrupt path. It parses an early boot parameter and then programs the FPGA NMI routing registers before the rest of the system relies on that behavior.

## Important APIs/data structures
Notable kernel-facing APIs used here are `early_param`.

## Control flow
This file follows a narrow subsystem-driven flow: initialization registers the hook or device, then later subsystem callbacks perform focused MMIO or GPIO work in response to userspace, driver probes, or hardware events.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/kernel.h`, `linux/string.h`, `mach/fpga.h`. It also depends on kernel services reached through `early_param`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: boot-command-line parsing uses `early_param`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Power-management and special-memory helpers are harder to test on non-target hardware, so regressions can survive until real-board validation.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: booting with alternate command-line values should reprogram the intended mode.
