# Research: sources/linux/arch/sh/boards/mach-sdk7786/fpga.c

## Purpose
This file discovers and initializes the SDK7786 FPGA control window. It gives the rest of the board code a stable MMIO base and version information for subsequent GPIO, NMI, IRQ, and SRAM helpers.

## Important APIs/data structures
The file is lightweight and mostly contributes static declarations or side effects through headers such as `linux/init.h`, `linux/io.h`, `linux/bcd.h`, `mach/fpga.h`, `linux/sizes.h`.

## Control flow
Control flow is simple and event-driven. Boot registration exposes the file's tables or callbacks, and later board or subsystem activity consumes them as needed.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/io.h`, `linux/bcd.h`, `mach/fpga.h`, `linux/sizes.h`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: integration is through local symbols, static tables, and the board code that includes or calls this file.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Because most symbols are static board glue, automated coverage is usually thin and runtime validation depends on the specific board revision being available.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: the file must compile, link, and avoid breaking boot on the matching board configuration.
