# Research: sources/linux/drivers/input/touchscreen/cyttsp_core.c

## Purpose

This file is the transport-independent core for Cypress TrueTouch Standard Product Gen3 touchscreen controllers. It implements bootloader exit, sysinfo configuration, operational mode setup, interrupt-driven multitouch reporting, input registration, and power management while delegating I2C/SPI transfers to bus operations.

## Important APIs/Data Structures

- `cyttsp_probe()` is the exported core probe entry used by bus wrappers.
- `ttsp_read_block_data()` and `ttsp_write_block_data()` retry bus operations through `struct cyttsp_bus_ops`.
- `cyttsp_power_on()` performs soft reset, bootloader checks, sysinfo reads, operational mode switch, and active-distance setup.
- `cyttsp_irq()` handles bootloader-ready completion, touch reads, optional handshake, bootloader fallback recovery, and MT reporting.
- `cyttsp_report_tchdata()` decodes up to four reported touches into up to 16 tracking-ID slots.
- `cyttsp_pm_ops` is exported for bus drivers.

## Control Flow

`cyttsp_probe()` allocates the variable-sized `struct cyttsp`, enables `vcpin` and `vdd`, obtains optional reset GPIO, parses device properties, initializes a direct MT input device, requests a disabled threaded IRQ, hard-resets the controller, powers it on, and registers input. Power-on enables the IRQ only around soft reset completion, reads bootloader registers, exits bootloader if a valid app exists, validates operational state, switches to sysinfo mode, writes configured timing registers, returns to operational mode, and configures active distance. Opening the input wakes the device with a register read and enables the IRQ; closing sends low-power mode and disables the IRQ. IRQ handling reads `cyttsp_xydata`, handshakes if requested, and either exits bootloader mode after an unexpected reset or reports multitouch data.

## Dependencies

- `cyttsp_core.h` defines register data layouts, state, and the bus-ops contract.
- GPIO descriptors for optional reset.
- Regulator bulk enable for `vcpin` and `vdd`.
- Linux input MT and touchscreen-property helpers.
- Device properties: `bootloader-key`, `use-handshake`, `active-distance`, `active-interval-ms`, `lowpower-interval-ms`, and `touch-timeout-ms`.

## Integration Points

- `cyttsp_i2c.c` and `cyttsp_spi.c` call `cyttsp_probe()` with bus-specific read/write functions and reuse exported PM ops.
- Board firmware must provide an eight-byte `bootloader-key`; parsing treats this property as required.
- Input consumers see a direct multitouch device named `Cypress TTSP TouchScreen`.

## Risks

- Bootloader and operational transitions rely on fixed delays, retries, and interrupt completion; marginal hardware can fail probe or resume.
- `ids` is sized as `CY_MAX_ID` but only the first four entries are filled; the reporting loop relies on `num_tch <= CY_MAX_FINGER`.
- The driver trusts firmware track IDs to be within the 0-15 slot range.
- Missing `bootloader-key` aborts probe even if default keys might work for some devices.
- Unexpected bootloader fallback during IRQ sets the state idle if recovery fails, stopping normal reporting.

## Test/Build Signals

- Build signal: `cyttsp_probe` and `cyttsp_pm_ops` are exported for bus modules.
- Probe signal: successful power-on proves reset, IRQ, bootloader exit, sysinfo, and operational-mode paths.
- Runtime signal: interrupts should report ABS_MT_POSITION_X/Y and ABS_MT_TOUCH_MAJOR with proper slot release.
- PM signal: input open/close and system suspend/resume should transition between active and low-power modes without losing IRQ balance.
