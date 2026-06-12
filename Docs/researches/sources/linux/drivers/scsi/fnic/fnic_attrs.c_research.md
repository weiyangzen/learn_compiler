# Research: sources/linux/drivers/scsi/fnic/fnic_attrs.c

## Purpose

`fnic_attrs.c` exposes a small sysfs attribute group for fnic SCSI hosts. It reports the driver state, driver version, and link state through read-only device attributes.

## Important APIs/Data Structures

- `fnic_show_state()` reads the `struct fnic` pointer from `shost_priv(class_to_shost(dev))` and emits `fnic_state_str[fnic->state]`.
- `fnic_show_drv_version()` emits `DRV_VERSION`.
- `fnic_show_link_state()` emits `Link Up` when the iport is neither `FNIC_IPORT_STATE_INIT` nor `FNIC_IPORT_STATE_LINK_WAIT`, otherwise `Link Down`.
- `DEVICE_ATTR()` declarations create `fnic_state`, `drv_version`, and `link_state` as read-only attributes.
- `fnic_host_attrs` and `fnic_host_attr_group` assemble the sysfs attribute group.
- `fnic_host_groups` exports the group array for SCSI host registration.

## Control Flow

When userspace reads a sysfs file, the kernel calls the corresponding show function. The show functions recover the fnic adapter from the SCSI host private area and format a single line with `sysfs_emit()`. There are no write paths.

## Dependencies

- Includes Linux string and device headers, SCSI host support, and `fnic.h`.
- Depends on `fnic_state_str[]`, `DRV_VERSION`, `struct fnic`, and iport state constants from fnic headers.
- Integrates with SCSI host registration through `fnic_host_groups`.

## Integration Points

The exported `fnic_host_groups` array is consumed when the fnic SCSI host is registered. These attributes provide user-visible diagnostics for the state machine managed by FDLS/FIP/link handling and the version constant defined in `fnic.h`.

## Risks

- The `shost_priv()` layout is assumed to contain a `struct fnic *`; this must match host allocation code.
- `fnic_show_state()` indexes `fnic_state_str` using `fnic->state`, so state values must remain in range.
- `link_state` is a simplified view based only on iport state; it may not capture every transient reset or FIP condition.
- No explicit locking is used while reading state, so output is a best-effort snapshot.

## Test/Build Signals

- Build signal is successful compilation and linkage of `fnic_host_groups`.
- Runtime checks include reading `/sys/class/scsi_host/host*/fnic_state`, `drv_version`, and `link_state` on a bound fnic adapter.
- Expected output is one newline-terminated value per attribute.
