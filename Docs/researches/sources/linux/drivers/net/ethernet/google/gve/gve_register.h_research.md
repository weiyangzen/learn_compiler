# Research: sources/linux/drivers/net/ethernet/google/gve/gve_register.h

## Purpose

This header defines the fixed device register layout and status-bit masks for the GVE PCI BAR register block. It is the low-level MMIO contract used by probe, admin queue setup, service work, link handling, reset handling, stats reporting, and driver status communication.

## Important APIs and Data Structures

- `struct gve_registers`: BAR register layout with device status, driver status, max TX/RX queues, admin queue PFN/doorbell/event counter/base/length fields, reserved bytes, and driver version byte register.
- `enum gve_device_status_flags`: device-to-driver status bits for reset request, link status, stats report request, and device reset state.
- `enum gve_driver_status_flags`: driver-to-device status bits for run and reset state.

## Control Flow

This file has no executable flow. `gve_main.c` maps the register BAR during probe, writes the driver version through `driver_version`, reads `max_tx_queues` and `max_rx_queues`, and later reads `device_status` in service work and XDP reconfiguration to detect reset requests, stats-report requests, and link state. Admin queue code outside the listed subset is expected to use the admin queue register fields declared here.

## Dependencies

The header depends on Linux endian integer types and `BIT()`. The fields are big-endian where the device ABI requires it, while `driver_version` is byte-addressed. It is included by `gve_main.c` and likely by admin queue setup code outside this scoped file list.

## Integration Points

`gve_probe` maps `struct gve_registers __iomem *` from `GVE_REGISTER_BAR`, writes the version string to `driver_version`, and reads queue limits. `gve_service_task` reads `device_status` and dispatches to reset, stats, and link handlers using the masks from this header. Link-status handling sets or clears netdevice carrier state. Reset handling schedules or performs full driver reset.

## Risks

This structure is a hardware ABI; field ordering, sizes, and endian treatment must match device firmware. The reserved three-byte gap before `driver_version` is part of the layout and must not be removed. Status bits may be level-triggered or latched by device behavior outside this file, so callers must read and react consistently. Misinterpreting queue-limit registers at probe can over-allocate netdevice queues.

## Test and Build Signals

Build coverage should verify all users agree on `struct gve_registers` field names and endian types. Runtime signals include successful BAR mapping, correct max queue discovery, visible driver version write, service-task response to link changes, device-requested reset, and stats-report requests.
