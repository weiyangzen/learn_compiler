# Research: sources/linux/arch/arm/mach-s3c/init.c

## Purpose
Implements legacy Samsung CPU-table lookup, UART device preparation, and ATAGS-era architecture initialization for S3C systems.

## Important APIs/Data Structures
- `s3c_lookup_cpu()` searches a `struct cpu_table` array by masked ID.
- `s3c_init_cpu()` records the selected CPU entry, prints the CPU name, invokes optional `map_io`, and enforces support/deprecation checks.
- `s3c24xx_init_uartdevs()` clones UART configuration and resource data into the static UART platform devices.
- `s3c24xx_init_uarts()` delegates UART initialization to the current CPU entry.
- `s3c_arch_init()` is the `arch_initcall()` that runs the selected CPU’s `init()` callback and registers prepared UART devices when using ATAGS.

## Control Flow
Boot code first calls `s3c_init_cpu()` with the detected ID and a CPU table, which locks in the matching CPU descriptor and optional IO map setup. If ATAGS boot is in use, board code then prepares UART devices through `s3c24xx_init_uarts()`/`s3c24xx_init_uartdevs()`. Finally `s3c_arch_init()` runs during the arch-init phase, skips itself on DT-only boots, executes the CPU-specific init callback, and registers the UART platform devices.

## Dependencies
Depends on the CPU-table contract from `cpu.h`, the static UART device arrays from `devs.h`, platform-device registration, and OF checks to bypass legacy paths on DT boots.

## Integration Points
This file is the orchestration layer for the old Samsung non-DT initialization path and ties together `cpu.c`, `dev-uart*.c`, and the static device model.

## Risks
It maintains both DT-aware bypasses and ATAGS-era static registration paths. If callers invoke the legacy helpers in the wrong order, UARTs or CPU-specific init can be silently skipped.

## Test/Build Signals
Built as part of the base S3C support. Useful signals are correct CPU identification logs, successful UART device registration in ATAGS boots, and clean no-op behavior on DT-only boots.
