# Research: sources/linux/arch/powerpc/sysdev/rtc_cmos_setup.c

## Purpose
Creates a `rtc_cmos` platform device on PowerPC systems that expose a PC-style CMOS RTC through firmware-described resources.

## Important APIs/Data Structures
The sole runtime entry point is `add_rtc()`, registered as an `fs_initcall`. It constructs up to two `struct resource` entries: one MMIO/I/O resource for the RTC and an optional IRQ resource on line 8.

## Control Flow
`add_rtc()` locates a `pnpPNP,b00` compatible node, translates its first address resource, and verifies that the resource start matches the hard-coded `RTC_PORT(0)` expectation. It then probes for either `chrp,iic` or `pnpPNP,000` as evidence of an i8259-style interrupt source and, if present, adds a fixed IRQ 8 resource before registering `rtc_cmos` as a simple platform device.

## Dependencies
Depends on OF node/resource parsing, `mc146818rtc` definitions for the port expectation, platform-device registration, and the convention that i8259 IRQ numbers remain 0..15 on PowerPC.

## Integration Points
This file connects firmware-described legacy RTC hardware to the generic `rtc_cmos` driver without modifying the IRQ checklist or requiring a dedicated bus driver.

## Risks
The logic is deliberately narrow: it assumes fixed RTC port numbering and hard-codes IRQ 8 whenever it infers an i8259 environment. If firmware exposes the RTC differently, the function quietly returns errors and no device is registered.

## Test/Build Signals
There are no explicit tests. Successful platform-device registration during `fs_initcall` and a working `rtc_cmos` binding are the runtime signals.
