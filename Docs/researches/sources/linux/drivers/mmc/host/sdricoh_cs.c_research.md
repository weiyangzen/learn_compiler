# Research: sources/linux/drivers/mmc/host/sdricoh_cs.c

## Purpose

This file implements an MMC host driver for Ricoh Secure Digital Card Readers found behind some Ricoh RL5c476 II CardBus/PCMCIA bridges. It is not an SDHCI driver; it directly polls Ricoh-specific registers, performs PIO block transfers, and registers a simple MMC host through the PCMCIA driver framework.

## Important APIs and Data Structures

- `struct sdricoh_host` stores the device pointer, MMC host, mapped I/O base, backing PCI device, and `app_cmd` state used to mark the command following `MMC_APP_CMD`.
- Register definitions include command, argument, response, status, init/reset, mode, block size, power, and data registers.
- Status flags include command finished, transfer finished, card inserted, card locked, command timeout, ready-to-read, ready-to-write, and busy.
- MMC host ops are `sdricoh_request()`, `sdricoh_set_ios()`, and `sdricoh_get_ro()`.
- The PCMCIA driver matches Ricoh product IDs and then searches PCI devices for `PCI_VENDOR_ID_RICOH` and `PCI_DEVICE_ID_RICOH_RL5C476`.

## Control Flow

`sdricoh_pcmcia_probe()` searches Ricoh CardBus bridge PCI devices and calls `sdricoh_init_mmc()` until a supported controller is found. Initialization validates PCI BAR size, maps the register window, checks the version register for `0x4000`, allocates an MMC host, sets host limits and capabilities, resets the controller, and calls `mmc_add_host()`.

Requests are fully synchronous from the driver's perspective. `sdricoh_request()` clears status, sets block size and data mode for data commands, sends the command through `sdricoh_mmc_cmd()`, reads response registers if needed, and if data is present iterates blocks through `sdricoh_blockio()`. Each block transfer polls for ready-to-read or ready-to-write, then reads or writes 32-bit data register chunks into the current scatterlist page. After all blocks, it switches data I/O state, waits for transfer-finished status, and calls `mmc_request_done()`.

`sdricoh_mmc_cmd()` handles app-command state by setting bit 6 in the next opcode, writes argument and command, and polls status for command completion using a timeout derived from `cmd->busy_timeout` or the default. `sdricoh_set_ios()` programs power and bus-width mode registers for `MMC_POWER_UP` and `MMC_POWER_ON`. Remove unregisters the MMC host, unmaps PCI I/O, releases the PCI device reference, and disables the PCMCIA device.

## Dependencies

The driver depends on PCMCIA core, PCI enumeration and I/O mapping, Linux MMC core, scatterlist/highmem helpers, MMIO accessors, and polling helpers. It does not use DMA, threaded IRQs, SDHCI, regulators, or runtime PM.

## Integration Points

- Registers as a `pcmcia_driver` via `module_pcmcia_driver()`.
- Uses PCI lookup to locate the CardBus bridge containing the controller.
- Exposes a minimal `mmc_host_ops` set to the MMC core.
- Module parameter `switchlocked` inverts write-protect reporting for notebooks with reversed lock status.

## Risks

The driver polls hardware synchronously for up to one second per command or data wait, so long stalls are possible. Data transfer assumes the request data layout can be addressed block-by-block from the first scatterlist page using `data->sg->offset + len * i`; complex scatterlists may be fragile. It has no card-detect callback and only limited IOS handling; frequency and voltage are noted as controller-managed. The app-command opcode manipulation is device-specific and could be brittle. Status error masking is based on observed register behavior and avoids checking timeout bits inside the poll loop because the hardware may not reset them reliably.

## Test/Build Signals

Build requires PCMCIA, PCI, and MMC host support. Runtime probe should log discovery of a matching PCMCIA product and a controller version of `0x4000`, followed by MMC host registration. Functional tests should cover command-only requests, short and multi-block PIO reads/writes, 136-bit responses, write-protect reporting with and without `switchlocked`, suspend/resume reset, detach cleanup, and timeout/error paths when status bits do not arrive.
