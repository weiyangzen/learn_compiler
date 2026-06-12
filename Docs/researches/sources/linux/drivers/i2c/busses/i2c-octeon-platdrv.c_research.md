# Research: sources/linux/drivers/i2c/busses/i2c-octeon-platdrv.c

## Purpose
`i2c-octeon-platdrv.c` is the Open Firmware/platform frontend for the shared OCTEON TWSI I2C core. It binds Cavium OCTEON platform devices, maps resources, wires interrupts and variant callbacks, initializes the shared core, and registers the Linux I2C adapter.

## Important APIs/Data Structures
The file uses `struct octeon_i2c` from `i2c-octeon-core.h`. It defines interrupt enable/disable variants for older controllers and CN7890-style controllers, a separate HLC ISR for CN7890, `octeon_i2c_functionality()`, the adapter algorithm calling `octeon_i2c_xfer()`, and platform lifecycle hooks `octeon_i2c_probe()` and `octeon_i2c_remove()`.

## Control Flow
Probe detects `cavium,octeon-7890-twsi` to decide whether two interrupt lines are used: one for HLC and one for core events. It maps the TWSI resource, reads `clock-frequency` or legacy `clock-rate`, obtains the system I/O clock from OCTEON platform code, initializes wait queues and interrupt callbacks, requests IRQs, enables broken IRQ checking for CN38XX, calls `octeon_i2c_init_lowlevel()`, programs the clock, populates the adapter template, attaches recovery info, and calls `i2c_add_adapter()`.

CN7890 interrupt callbacks use IRQ_NOAUTOEN plus atomic counters to avoid repeated disable calls. Non-CN7890 callbacks manipulate TWSI_INT enable bits directly. Remove unregisters the adapter; devm-managed resources handle MMIO and IRQ cleanup.

## Dependencies
The file depends on platform devices, OF matching/properties, OCTEON architecture helpers from `asm/octeon/octeon.h`, interrupts, MMIO, and the shared OCTEON core. It requires a valid `clock-frequency` or `clock-rate` property.

## Integration Points
OF compatibles are `cavium,octeon-3860-twsi` and `cavium,octeon-7890-twsi`. The adapter exposes I2C, SMBus emulation except quick, SMBus read block data, and SMBus block process call. It sets retries, a short adapter timeout, OF node linkage, and `octeon_i2c_recovery_info` from the core.

## Risks
Interrupt numbering differs for CN7890; wrong DT IRQ order breaks transfer completion. Atomic interrupt enable counters guard duplicate disables, so callback changes must preserve counter semantics. The platform frontend sets only a subset of register offsets; block-mode offsets remain zero here, so block HLC paths are not available. The shared core's OcteonTX2 PCI-specific clock helper should be considered carefully in platform contexts.

## Test/Build Signals
Build for OCTEON platform support with OF and the shared core. Runtime validation includes probe logs, adapter registration, correct handling of both compatible strings, IRQ-driven transfer completion, CN7890 HLC/core IRQ behavior, CN38XX broken IRQ fallback, clock property parsing, and bus recovery through the core callbacks.
