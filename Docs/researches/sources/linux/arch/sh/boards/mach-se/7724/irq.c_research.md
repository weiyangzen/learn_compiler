# Research: sources/linux/arch/sh/boards/mach-se/7724/irq.c

## Purpose
This file implements board-level interrupt plumbing for `mach-se`. It translates FPGA, ASIC, or external interrupt sources into Linux IRQ semantics and installs the controller or demultiplexing logic needed by drivers on this board.

## Important APIs/data structures
Key functions include `fpga2irq`, `disable_se7724_irq`, `enable_se7724_irq`, `se7724_irq_demux`. Local helper structs include `fpga_irq`. Notable kernel-facing APIs used here are `generic_handle_irq`, `handle_level_irq`.

## Control flow
The normal path starts with controller registration during boot, then runtime interrupt entry masks or acknowledges the parent source, inspects status bits, and dispatches child IRQs through generic handlers before unmasking again.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/irq.h`, `linux/interrupt.h`, `linux/export.h`, `linux/topology.h`, `linux/io.h`, `linux/err.h`, `mach-se/mach/se7724.h`. It also depends on kernel services reached through `generic_handle_irq`, `handle_level_irq`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: integration is through local symbols, static tables, and the board code that includes or calls this file.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Interrupt files add masking and acknowledge-order hazards: a bad demux loop can lose events, livelock, or dispatch the wrong child IRQ.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: the file must compile, link, and avoid breaking boot on the matching board configuration.
