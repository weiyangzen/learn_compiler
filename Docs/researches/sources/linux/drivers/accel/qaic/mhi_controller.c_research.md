# Research: sources/linux/drivers/accel/qaic/mhi_controller.c

## Purpose
`mhi_controller.c` provides the QAIC-side MHI controller bring-up and reset glue. It describes the QAIC MHI channels/events for different device families, registers an `mhi_controller`, powers the MHI stack up, and manages reset/power-down sequencing.

## Important APIs/data structures
- Per-family firmware image path table `fw_image_paths[]`.
- Large static `mhi_channel_config` arrays for AIC100 and AIC200, plus matching `mhi_event_config` and `mhi_controller_config` tables.
- Public entrypoints: `qaic_mhi_register_controller()`, `qaic_mhi_free_controller()`, `qaic_mhi_start_reset()`, `qaic_mhi_reset_done()`.
- Register callbacks: `mhi_read_reg()`, `mhi_write_reg()`, runtime get/put stubs, and `mhi_status_cb()`.
- Reset helper: `mhi_reset_and_async_power_up()`.

## Control flow
- Registration selects a family-specific controller config, allocates and initializes `struct mhi_controller`, fills IRQ and BAR details, assigns firmware image path and controller name, then calls `mhi_register_controller()`, `mhi_prepare_for_power_up()`, and `mhi_async_power_up()`.
- If initial async power-up returns `-EIO` while the device is in SBL execution environment, the code performs an SoC reset and retries power-up from PBL.
- `mhi_status_cb()` logs fatal errors and invokes `qaic_dev_reset_clean_local_state()` on system-error callbacks so local driver state matches device reset state.
- `qaic_mhi_free_controller()` powers the controller down, unprepares it, and unregisters it. Reset helpers split this into a start-reset power-down and a reset-done async power-up.
- `mhi_read_reg()` contains a targeted quirk for the unreliable `SOC_HW_VERSION` register at offset `0x224`, returning a fixed value instead of trusting hardware reads.

## Dependencies
- MHI core APIs and enums from `<linux/mhi.h>`.
- PCI allocation/logging and BAR management.
- QAIC device state from `qaic.h`.
- Module parameter `mhi_timeout_ms` provides tunable controller timeout behavior.

## Integration points
- QAIC device probe code calls `qaic_mhi_register_controller()` with the PCI device, mapped MHI BAR, IRQ, MSI-sharing mode, and family.
- The MHI status callback bridges transport-level failures into QAIC device-reset cleanup.
- Channel naming in the static configs aligns this file with other QAIC modules such as control, SSR, logging, timesync, and telemetry support.

## Risks
- The static channel tables are effectively an ABI with QAIC firmware/boot environments. Wrong channel IDs, execution-environment masks, or element counts would break transport silently.
- Registration and retry paths are family-aware but not heavily abstracted; adding a new family would require consistent updates across multiple arrays and config tables.
- The `SOC_HW_VERSION` quirk hardcodes a value, which is pragmatic but fragile if hardware variants diverge.
- Runtime get/put callbacks are no-ops, so PM assumptions are delegated entirely to outer QAIC driver layers.

## Test/build signals
- Build signal: this file is the QAIC subset’s main MHI dependency and requires `MHI_BUS`.
- Runtime signals include PCI error logs on controller registration/power-up failure and status-callback errors on fatal/system faults.
- Important validation paths are: AIC100/AIC200 registration, SBL-retry power-up, reset start/done sequencing, and operation with shared MSI versus dedicated MHI IRQs.
