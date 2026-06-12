# Research: sources/linux/drivers/scsi/qedf/qedf_attr.c

## Purpose

`qedf_attr.c` provides host sysfs attributes and a binary sysfs interface for QEDF diagnostic GRC dumps. It exposes derived FCoE MAC and FKA period data, chooses the physical base adapter for NPIV/vport cases, triggers firmware GRC capture, and wires the `grcdump` binary file into the SCSI host device.

## Important APIs and Data Structures

- `qedf_is_vport()` tests whether the local FC port is an NPIV vport.
- `qedf_get_base_qedf()` maps a vport context back to the base physical `qedf_ctx` through `vport_to_shost()`, `shost_priv()`, and `lport_priv()`.
- `fcoe_mac_show()` derives the FCoE MAC from `fc_host_port_id()` and `fc_fcoe_set_mac()`.
- `fka_period_show()` reads `qedf->ctlr.sel_fcf->fka_period`, using the base context for vports.
- `qedf_capture_grc_dump()` calls `qedf_get_grc_dump()` through `qed_ops->common`, marks `QEDF_GRCDUMP_CAPTURE`, and emits a uevent.
- `qedf_sysfs_read_grcdump()` and `qedf_sysfs_write_grcdump()` implement the binary sysfs read/write operations for `grcdump`.
- `qedf_host_groups` provides normal host attributes; `bin_file_entries` provides the binary GRC dump file passed to helper APIs from `qedf_dbg.c`.

## Control Flow

Host attribute reads derive data from the SCSI host's `fc_lport` and `qedf_ctx`. `fcoe_mac_show()` converts the FC port id into the expected FCoE MAC and prints it. `fka_period_show()` optionally maps vports to the base port, then reports the selected FCF keepalive period or `-1` if no FCF is selected.

The GRC path is write-triggered. Writing `1` to `grcdump` calls `qedf_capture_grc_dump()`, which ignores duplicate captures, asks firmware/common QED ops to fill the preallocated dump buffer, sets the capture flag, and emits `GRCDUMP=<host_no>`. Writing `0` clears the buffer and flag. Reads return the captured buffer through `memory_read_from_buffer()` only when the capture bit is set.

## Dependencies

The file depends on `qedf.h` for all driver state and on debug/sysfs helpers declared by `qedf_dbg.h` and implemented in `qedf_dbg.c`. It depends on libfc/libfcoe helpers for vport, host, FCF, and FCoE MAC handling, and on the external `qed_ops` firmware operations table.

## Integration Points

- `qedf_create_sysfs_ctx_attr()` and `qedf_remove_sysfs_ctx_attr()` are called by adapter setup/teardown code outside this file to add/remove the `grcdump` binary attribute.
- `qedf_host_groups` is exported for SCSI host registration.
- `qedf_capture_grc_dump()` is also a shared diagnostic hook declared in `qedf.h`.
- The uevent emitted here is created by `qedf_uevent_emit()` from `qedf_dbg.c`.

## Risks

- `qedf_get_base_qedf()` returns `NULL` for non-vports, so callers must only use that result after checking `qedf_is_vport()`. This file follows that pattern.
- `qedf_sysfs_write_grcdump()` writes `buf[1] = 0` before parsing, assuming enough writable bytes in the sysfs buffer for the accepted input shape.
- GRC reads from a vport use the current context's capture flag and buffer, while capture itself redirects to the base context. Consumers should verify vport behavior if diagnostics are important there.
- Duplicate capture is suppressed until users clear the flag, so stale dumps are possible by design.

## Test/Build Signals

- Build coverage should verify `DEVICE_ATTR_RO`, `qedf_host_groups`, and binary sysfs callback signatures against the kernel version.
- Runtime signals include presence of `fcoe_mac`, `fka_period`, and `grcdump` under the SCSI host, correct `GRCDUMP=<host_no>` uevent emission, successful dump reads after writing `1`, and clearing behavior after writing `0`.
