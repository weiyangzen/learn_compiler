# Research: sources/linux/drivers/edac/aspeed_edac.c

## Purpose
This file provides an interrupt-driven EDAC driver for Aspeed BMC SDRAM controllers. It wraps the memory controller registers with a custom regmap backend, decodes recoverable and unrecoverable ECC counts from the interrupt status register, and reports them through the EDAC memory-controller core.

## Important APIs/data structures
- Global `aspeed_regmap`: regmap instance backed by custom MMIO callbacks because writes must unlock the protected MCR register bank first.
- `regmap_reg_write()/regmap_reg_read()`: low-level accessors that implement the MCR protection handshake.
- `count_rec()` and `count_un_rec()`: helper routines that translate hardware counts and logged addresses into EDAC CE/UE reports.
- `mcr_isr()`: main interrupt handler; reads counts and addresses, clears interrupt state, and dispatches reports.
- `init_csrows()`: uses the device tree `/memory` node and MCR configuration register to initialize `csrow`/DIMM metadata.
- The file uses a classic two-layer EDAC layout: one chip-select row and one channel.

## Control flow
- `aspeed_probe()` maps the controller registers, creates the regmap, and rejects the device if ECC mode was not enabled by firmware.
- Probe forces `edac_op_state = EDAC_OPSTATE_INT`, allocates an `mci`, fills capability fields, and derives memory size/type from `/memory` plus the DRAM-type bit.
- After `edac_mc_add_mc()` succeeds, `config_irq()` obtains the platform IRQ, registers `mcr_isr()`, and enables CE/UE interrupt bits in `ASPEED_MCR_INTR_CTRL`.
- On interrupt, `mcr_isr()` reads the interrupt register, extracts recoverable and unrecoverable counts, fetches the first/last error addresses, toggles the clear bit to reset flags, and then calls the count helpers.
- `count_rec()` reports all but the last recoverable error without address detail, then reports the final event using `ASPEED_MCR_ADDR_REC`.
- `count_un_rec()` reports the first unrecoverable address from `ASPEED_MCR_ADDR_UNREC` and folds any extra UEs into a no-address report.
- `aspeed_remove()` disables interrupts and removes the `mci` from EDAC.

## Dependencies
- EDAC MC core interfaces from `<linux/edac.h>` and `edac_module.h`.
- Regmap framework with custom raw MMIO callbacks.
- OF helpers such as `of_find_node_by_name()` and `of_address_to_resource()` to discover RAM layout.
- Platform IRQ and MMIO resource helpers.

## Integration points
- The driver depends on boot firmware configuring ECC before Linux boots; the probe path returns `-EPERM` otherwise.
- Error reports use `edac_mc_handle_error()`, so they update generic EDAC counters and appear under the standard MC sysfs hierarchy.
- The use of `/memory` means the physical memory range seen by firmware and the controller’s ECC view must agree.

## Risks
- `aspeed_regmap` is a global rather than per-device pointer, so the code implicitly assumes only one active Aspeed EDAC instance.
- The driver records only one recoverable and one unrecoverable address, so bursty error storms lose per-event location detail.
- `/memory` lookup is coarse and assumes a single memory node/resource; unusual DT layouts could make the size mapping incomplete.
- ECC configuration is external to the driver, so “driver works but no ECC enabled” is a likely deployment failure mode.

## Test/build signals
- Built as a `module_platform_driver()` with OF matches for AST2400, AST2500, and AST2600 SDRAM EDAC compatibles.
- Runtime success signals are IRQ registration, `edac_mc_add_mc()` success, and incrementing EDAC counters on real or synthetic ECC interrupts.
- No in-file selftests or debugfs injection support are present; verification is mainly integration testing against platform firmware and interrupt delivery.
