# Research: sources/linux/drivers/spi/spi-nxp-xspi.c

## Purpose

This file implements the NXP xSPI controller as a `spi-mem` host driver for flash-style memories. The controller is programmed through LUT entries generated from each `spi_mem_op`, supports SDR and DTR protocols, can access read data through either an AHB memory-mapped window or IP-triggered FIFO transactions, and uses runtime PM to keep the peripheral clock enabled only around active operations.

## Important APIs/data structures

- `struct nxp_xspi` is the controller-private state: register base, AHB mapping state, memory-map physical range, clock, completion, device-type data, operation mutex, selected chip select, DTR state, and cached operation frequency.
- `struct nxp_xspi_devtype_data` describes FIFO sizes, AHB buffer size, and quirks such as `XSPI_QUIRK_USE_IP_ONLY`.
- `nxp_xspi_mem_ops` wires the driver into the SPI memory framework with `.supports_op`, `.adjust_op_size`, `.exec_op`, and `.get_name`.
- `nxp_xspi_mem_caps` advertises DTR, per-operation frequency, and 16-bit swap support.
- `nxp_xspi_prepare_lut()` constructs the five-register LUT sequence for command, address, dummy, data, and stop phases.
- `nxp_xspi_do_op()`, `nxp_xspi_ahb_read()`, `nxp_xspi_fill_txfifo()`, and `nxp_xspi_read_rxfifo()` are the core data movement helpers.

## Control flow

Probe allocates a managed SPI host, resolves device-type data from OF match data, maps the `"base"` register window, records the `"mmap"` resource as the flash window, gets the `"per"` clock, enables runtime PM, clears pending flags, applies `nxp_xspi_default_setup()`, requests the IRQ, initializes the mutex/completion, registers cleanup, and finally registers the controller with `mem_ops`.

Each memory operation enters `nxp_xspi_exec_op()`, takes the per-controller mutex, resumes runtime PM, polls for the controller not busy, selects/reconfigures the target through `nxp_xspi_select_mem()`, writes a fresh LUT, and chooses AHB read or IP operation. Reads inside the mapped flash range prefer `memcpy_fromio()` from a cached ioremap window unless the device type requires IP-only access. Writes and out-of-window reads use IP control registers, TX/RX FIFOs, a transfer-complete interrupt, and a completion wait. After every operation the controller is software-reset.

Suspend and resume force runtime PM suspend/resume and restore default controller setup after system resume. Runtime suspend disables the module and clock; runtime resume enables both.

## Dependencies

The driver depends on the Linux SPI memory API, platform devices, OF match data, MMIO helpers, completions, mutexes, clocks, pinctrl sleep/default states, runtime PM, and interrupt delivery. It expects named platform resources `"base"` and `"mmap"` plus a `"per"` clock and an IRQ. It uses register definitions local to this file and SPI memory operation fields such as bus widths, DTR flags, dummy cycles, data direction, `max_freq`, and `swap16`.

## Integration points

The main integration point is `devm_spi_register_controller()` with `ctlr->mem_ops` and `ctlr->mem_caps`; upper layers interact through `spi_mem_exec_op()` rather than normal `transfer_one`. OF compatible `"nxp,imx94-xspi"` selects the `imx94_data` FIFO and AHB settings. Runtime PM and system PM integrate with the driver model. The IRQ handler completes IP transfers when the transfer-finished flag appears.

## Risks

Clock and DDR/DLL reconfiguration are tied to operation frequency and protocol; stale `selected`, `flags`, or `pre_op_rate` state could produce subtle timing failures. AHB read remapping is manually cached and unmapped, so address/length arithmetic and resource sizing matter. IP reads/writes rely on FIFO watermark rules and 4-byte alignment workarounds. Timeouts use `WARN_ON()` in several FIFO paths, indicating hardware-stall conditions become noisy kernel diagnostics. The driver assumes only up to two chip selects and has a single LUT index, so concurrent operation is serialized by the mutex.

## Test/build signals

Build integration is signaled by `module_platform_driver(nxp_xspi_driver)`, OF table export via `MODULE_DEVICE_TABLE(of, nxp_xspi_dt_ids)`, and module metadata. Runtime validation paths include probe failures for missing match data/resources/clock/IRQ, controller busy polling, IRQ completion timeout in `nxp_xspi_do_op()`, DLL lock polling, and runtime PM acquisition errors.
