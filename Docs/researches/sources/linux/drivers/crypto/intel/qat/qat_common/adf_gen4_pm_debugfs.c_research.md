# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_pm_debugfs.c

## Purpose
This file implements the generation-4 debugfs/status dump for power management. It queries firmware for PM state, formats selected bitfields into readable key/value sections, and appends host-maintained interrupt/message counters and live CSR values.

## Important APIs/Data Structures
- `pm_status_row` arrays `pm_fuse_rows`, `pm_info_rows`, `pm_ssm_rows`, `pm_log_rows`, `pm_event_rows`, and `pm_csrs_rows` define which fields to print.
- `adf_gen4_print_pm_status()`: allocates buffers, DMA-maps a `struct icp_qat_fw_init_admin_pm_info`, invokes `adf_get_pm_info()`, formats output, and returns it via `simple_read_from_buffer()`.
- `adf_gen4_init_dev_pm_data()`: registers the print callback and marks PM debug data as present.

## Control Flow
The print routine allocates two page-sized buffers, DMA-maps the firmware info buffer, requests PM info from firmware, then uses helper printers from `adf_pm_dbgfs_utils.h` to emit sections for fuse info, PM state, SSM state, PM logs/events, software-maintained counters, and upper-case raw CSR fields. It also reads `CPM_PM_HOST_MSG` and `CPM_PM_INTERRUPT` directly from hardware before copying the assembled text to userspace.

## Dependencies
The file depends on admin PM query support (`adf_get_pm_info()`), DMA mapping, PM field masks from `adf_gen4_pm.h`, the firmware PM-info layout from `icp_qat_fw_init_admin.h`, and generic PM debugfs formatting helpers.

## Integration Points
It reads software counters from `accel_dev->power_management`, so it complements the runtime PM interrupt handler in `adf_gen4_pm.c`. The `print_pm_status` callback registered here is the hook other debugfs plumbing uses to expose PM status.

## Risks
The function allocates and DMA-maps on read, so memory pressure or DMA mapping failure makes debugfs reporting unavailable. It assumes the firmware PM-info structure fits in one page and asserts that at build time. Because the output mixes firmware-provided state and live CSR reads, readers must treat it as a snapshot that may not be perfectly atomic.

## Test/Build Signals
The `static_assert(sizeof(struct icp_qat_fw_init_admin_pm_info) < PAGE_SIZE)` is an explicit build signal. Runtime validation is the ability to read a coherent PM status report and see software IRQ counters increment as PM events occur.
