# Research: sources/linux/arch/sh/boards/mach-sdk7786/sram.c

## Purpose
This file maps a small FPGA-backed SRAM region into the generic SH SRAM pool. Its purpose is to discover the board-local memory window, enable it, and hand it to `gen_pool` so later code can allocate from it.

## Important APIs/data structures
Notable kernel-facing APIs used here are `postcore_initcall`.

## Control flow
This file follows a narrow subsystem-driven flow: initialization registers the hook or device, then later subsystem callbacks perform focused MMIO or GPIO work in response to userspace, driver probes, or hardware events.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/kernel.h`, `linux/types.h`, `linux/io.h`, `linux/string.h`, `mach/fpga.h`, `asm/sram.h`, `linux/sizes.h`. It also depends on kernel services reached through `postcore_initcall`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `fpga_sram_init`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Power-management and special-memory helpers are harder to test on non-target hardware, so regressions can survive until real-board validation.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `fpga_sram_init`.
