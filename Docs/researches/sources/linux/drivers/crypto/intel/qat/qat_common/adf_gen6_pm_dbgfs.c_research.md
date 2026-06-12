# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen6_pm_dbgfs.c

## Purpose
This file implements generation-6 PM debug/status output. It is analogous to the gen4 PM debugfs path but reports a smaller set of PM fields and presents gen6 PM as `ACTIVE` mode.

## Important APIs/Data Structures
- `pm_status_row` tables: `pm_fuse_rows`, `pm_info_rows`, `pm_ssm_rows`, and `pm_csrs_rows`.
- `adf_gen6_print_pm_status()`: allocates buffers, DMA-maps firmware PM-info memory, calls `adf_get_pm_info()`, formats the report, reads the live PM interrupt CSR, and copies the text to userspace.
- `adf_gen6_init_dev_pm_data()`: installs the print callback and marks PM data present.

## Control Flow
The read path allocates a page-sized PM info buffer and output buffer, maps the info buffer for DMA, fetches PM data from firmware, formats sections for fuse info, PM state, SSM PM state, and raw CSR values, then appends the live `CPM_PM_INTERRUPT` register before returning through `simple_read_from_buffer()`.

## Dependencies
It depends on admin PM query support, DMA mapping, field masks from `adf_gen6_pm.h`, generic PM debugfs formatting helpers, and the firmware PM-info structure definition.

## Integration Points
This file plugs into the generic `accel_dev->power_management.print_pm_status` callback path and complements any gen6 runtime PM support outside this subset by exposing firmware/admin state to debugfs.

## Risks
Like the gen4 debugfs path, reporting can fail under memory or DMA mapping pressure. The output is a mixed snapshot of firmware-provided state and live CSR values, so strict atomicity is not guaranteed. The file uses mutable `static struct pm_status_row` arrays, though they are treated as read-only.

## Test/Build Signals
The same page-size static assertion used in gen4 appears here, ensuring the firmware PM-info object fits the chosen buffer. Runtime success is a readable PM report with sensible fuse and PM-state fields.
