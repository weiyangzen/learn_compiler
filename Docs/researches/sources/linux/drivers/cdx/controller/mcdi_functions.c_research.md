# Research: sources/linux/drivers/cdx/controller/mcdi_functions.c

## Purpose
This file provides typed helper wrappers around the generic MCDI RPC engine for CDX-specific firmware commands. It converts raw command buffers into structured controller operations such as bus enumeration, device discovery, reset, MSI programming, and control-flag toggling.

## Important APIs/data structures
- Enumeration helpers:
  - `cdx_mcdi_get_num_buses()`
  - `cdx_mcdi_get_num_devs()`
  - `cdx_mcdi_get_dev_config()`
- Control helpers:
  - `cdx_mcdi_bus_enable()`
  - `cdx_mcdi_bus_disable()`
  - `cdx_mcdi_write_msi()`
  - `cdx_mcdi_reset_device()`
  - `cdx_mcdi_bus_master_enable()`
  - `cdx_mcdi_msi_enable()`
- Internal flag helpers:
  - `cdx_mcdi_ctrl_flag_get()`
  - `cdx_mcdi_ctrl_flag_set()`

## Control flow
- Each helper declares request/response buffers with `MCDI_DECLARE_BUF`, fills request fields with `MCDI_SET_*`, issues a synchronous `cdx_mcdi_rpc()`, validates output length, and extracts response fields.
- `cdx_mcdi_get_dev_config()` is the largest path: it decodes requester IDs, MSI counts, vendor/device/class metadata, and up to four MMIO regions into `struct cdx_dev_params`.
- Bus-master enable and MSI enable both use a read-modify-write flag pattern: fetch current control flags, clear or set one bit, then push them back with `MC_CMD_CDX_DEVICE_CONTROL_SET`.

## Dependencies
- `mcdi_functions.h`, `mcdid.h`, and thus the protocol catalog in `mc_cdx_pcol.h`.
- `cdx_mcdi_rpc()` from `mcdi.c`.
- `struct cdx_dev_params` from `../cdx.h`.

## Integration points
- `cdx_controller.c` uses these helpers to implement the controller’s `scan`, `bus_enable`, `bus_disable`, and `dev_configure` callbacks.
- `cdx_msi.c` ultimately reaches `cdx_mcdi_write_msi()` and `cdx_mcdi_msi_enable()` through controller callbacks.

## Risks
- Strict `outlen` equality checks are good for protocol discipline but make the code brittle to firmware versioning changes that extend responses.
- `cdx_mcdi_get_dev_config()` only maps MMIO resources and ignores any future non-MMIO resource types the protocol may gain.
- Control-flag updates are not atomic on the firmware side because they perform get then set; concurrent writers could race if firmware exposes shared state.

## Test/build signals
- Build success depends on protocol macros matching helper expectations.
- Runtime signals are successful enumeration counts, correctly populated resources, and zero-error control operations.
- Mismatched response lengths immediately produce `-EIO`, which is a strong diagnostic signal for protocol skew.
