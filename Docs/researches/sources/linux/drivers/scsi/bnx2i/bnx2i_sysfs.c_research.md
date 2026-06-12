# Research: sources/linux/drivers/scsi/bnx2i/bnx2i_sysfs.c

## Purpose

`bnx2i_sysfs.c` defines the bnx2i SCSI host sysfs attributes used to inspect and tune per-connection send queue and command-cell sizing. It is a small companion to `bnx2i_iscsi.c`, exporting attribute groups consumed by the bnx2i `scsi_host_template`.

## Important APIs and Data Structures

- `bnx2i_dev_to_hba()` converts a sysfs `struct device` for a SCSI host into the driver's `struct bnx2i_hba` via `class_to_shost()` and `iscsi_host_priv()`.
- `bnx2i_show_sq_info()` and `bnx2i_set_sq_info()` expose `hba->max_sqes`.
- `bnx2i_show_ccell_info()` and `bnx2i_set_ccell_info()` expose `hba->num_ccell`.
- `DEVICE_ATTR(sq_size, ...)` and `DEVICE_ATTR(num_ccell, ...)` create writable root-only attributes with read access.
- `bnx2i_dev_groups[]` is the exported attribute-group array used by `bnx2i_host_template.shost_groups`.

## Control Flow

Read-side flow is direct: sysfs invokes a show function, the device is mapped to `struct bnx2i_hba`, and the current value is formatted as hexadecimal plus newline.

Write-side flow first refuses changes if `hba->ofld_conns_active` is nonzero. For `sq_size`, it chooses a chip-specific maximum based on whether the adapter is a 57710-class device, parses a hex value with `sscanf()`, and accepts it only if it is within `[BNX2I_SQ_WQES_MIN, max]` and is a power of two. For `num_ccell`, it accepts a parsed hex value only within `[BNX2I_CCELLS_MIN, BNX2I_CCELLS_MAX]`. Invalid values are silently ignored while still returning `count`; busy devices log an error and return zero.

## Dependencies

- `bnx2i.h` supplies `struct bnx2i_hba`, chip-type flags, queue-size bounds, and the exported declaration for `bnx2i_dev_groups`.
- SCSI host sysfs infrastructure supplies `class_to_shost()` and consumes `struct attribute_group`.
- libiscsi host-private storage supplies `iscsi_host_priv()`.
- Kernel helper `is_power_of_2()` validates send queue sizing.

## Integration Points

- `bnx2i_dev_groups` is referenced by `bnx2i_iscsi.c` in `bnx2i_host_template.shost_groups`, so these attributes appear under the bnx2i SCSI host device.
- The values controlled here are initialized in HBA allocation and later affect connection/session queue sizing and command allocation behavior.
- The `ofld_conns_active` gate coordinates with endpoint allocation/free in `bnx2i_iscsi.c` to prevent queue geometry changes while offloaded connections exist.

## Risks

- The setters parse only hexadecimal-style input due to `" 0x%x "`, so decimal writes may not behave as users expect.
- Returning `count` even when a value is out of range makes invalid writes appear successful.
- Returning zero for busy-device writes is unusual for sysfs stores and may confuse userspace retry/error handling.
- There is no explicit locking around `max_sqes` or `num_ccell`; safety relies on the active-connection gate and the broader driver lifecycle.

## Test and Build Signals

- Build signal is successful compilation with the bnx2i driver and resolution of `bnx2i_dev_groups` from `bnx2i_iscsi.c`.
- Runtime signals are the presence of `sq_size` and `num_ccell` under the bnx2i SCSI host sysfs directory, correct hexadecimal reads, accepted writes before connections exist, and rejected writes while `ofld_conns_active` is nonzero.
- Boundary tests should cover minimum, maximum, non-power-of-two SQ values, chip-specific SQ maximums, and CCELL out-of-range writes.
