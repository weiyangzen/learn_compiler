# Research: sources/linux/include/linux/ssb/ssb_driver_mips.h

## Purpose
This header defines SSB MIPS core support structures and APIs for Broadcom embedded systems, including serial ports, parallel flash, serial flash, CPU clock, and IRQ mapping.

## Important APIs/Data Structures
Important structures are `ssb_serial_port`, `ssb_pflash`, `ssb_sflash`, and `ssb_mipscore`. APIs include `ssb_mipscore_init()`, `ssb_cpu_clock()`, and `ssb_mips_irq()` when MIPS core support is enabled, with stubs otherwise.

## Control Flow
When available, MIPS core initialization discovers CPU-facing resources, flash, and serial ports. Later helpers query CPU clock and map SSB devices to MIPS IRQs. Disabled configurations compile to no-op or default-return stubs.

## Dependencies
It depends on SSB devices, Broadcom MIPS platform support, serial-port representation, and the MIPS-core configuration option.

## Integration Points
The header connects SSB bus discovery to embedded MIPS platform initialization, flash resources, UART enumeration, and IRQ assignment.

## Risks
Risks include relying on MIPS helpers when the driver option is disabled, incorrect IRQ routing for cores, and stale flash/serial resource descriptions during early boot.

## Test/Build Signals
Signals include MIPS SSB builds, boot-time MIPS core initialization, CPU clock checks, serial-port enumeration, flash resource registration, and IRQ mapping validation.
