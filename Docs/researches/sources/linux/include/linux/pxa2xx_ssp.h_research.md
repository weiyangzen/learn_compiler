# Research: sources/linux/include/linux/pxa2xx_ssp.h

## Purpose
Defines register offsets, bit fields, device types, and helper APIs for PXA2xx-family SSP controllers and related Intel variants.

## Important APIs/Data Structures
The header defines many `SSCR*`, `SSSR`, FIFO threshold, timing, and variant-specific bit macros. `enum pxa_ssp_type` identifies controller variants. `struct ssp_device` stores device, clock, MMIO base, physical base, label, port, type, use count, IRQ, and firmware node. Helpers read/write registers and enable/disable the SSP.

## Control Flow
Drivers request an SSP by port or OF node when `CONFIG_PXA_SSP` is enabled, access registers through raw MMIO helpers, and set or clear `SSCR0_SSE` to enable or disable the port. Disabled builds return `NULL` request stubs.

## Dependencies
Includes bit, compiler, I/O, Kconfig, list, and type headers; references clk, device, and device_node.

## Integration Points
SPI, audio, and platform code for PXA/MMP/Intel SSP hardware use the register definitions and request/free API.

## Risks
Variant-specific masks and thresholds differ; applying the wrong type can program invalid bits. Raw MMIO helpers rely on valid mappings and ordering handled by callers.

## Test/Build Signals
Build with `CONFIG_PXA_SSP`; hardware tests should cover request/free, register programming, enable/disable, FIFO thresholds, and variant-specific paths.
