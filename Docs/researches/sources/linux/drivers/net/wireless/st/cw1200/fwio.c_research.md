# Research: sources/linux/drivers/net/wireless/st/cw1200/fwio.c

## Purpose
This file detects CW1200 hardware type/revision and loads firmware into the device through APB/AHB/register I/O before switching the device into message mode.

## Important APIs/data structures
The exported API is `cw1200_load_firmware`. Important helpers are `cw1200_get_hw_type`, `cw1200_load_firmware_cw1200`, `config_reg_read`, and `config_reg_write`. It uses firmware filenames from `fwio.h`, hardware constants from `hwio.h`, and `struct cw1200_common` fields `hw_type`, `hw_revision`, `hw_refclk`, `sdd_path`, `pdev`, and BA masks.

## Control flow
`cw1200_load_firmware` reads and validates the config register, deduces hardware type, writes and verifies the DPLL value, wakes the device, determines silicon revision via AHB reads, validates access mode, and dispatches to the firmware loader. The loader selects firmware/SDD names by revision, initializes the bootloader control area, releases the CPU, requests firmware, waits for bootloader readiness, writes firmware blocks into the download FIFO, updates the put pointer, waits for completion, and releases firmware memory. After load, interrupts are enabled and config is switched from access mode to message mode.

## Dependencies
It depends on firmware loading APIs, delays, `hwio.c` register/APB/AHB access, bus IRQ enable locking, `cw1200_dpll_from_clk`, and firmware/SDD constants.

## Integration points
`main.c` calls `cw1200_load_firmware` during core probe before waiting for the WSM startup indication. `sta.c` later loads the selected SDD file through `priv->sdd_path`.

## Risks
CW1x60 firmware loading is explicitly unsupported. Bad config values, DPLL mismatch, bootloader timeout, FIFO timeout, or non-success download status abort probe. Correct interrupt enable locking is required. Firmware and SDD filename selection must match silicon revision.

## Test/build signals
Build requires `request_firmware`, HWIO helpers, and exported DPLL helper. Runtime signals are hardware revision logs, "Firmware download completed", transition to message mode, and subsequent WSM startup within the core probe timeout.
