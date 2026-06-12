# Research: sources/linux/drivers/scsi/qedi/qedi_sysfs.c

## Purpose

`qedi_sysfs.c` adds qedi-specific read-only SCSI host sysfs attributes. It exposes link state and link speed through a host attribute group referenced by the qedi SCSI host template.

## Important APIs and Data Structures

- `qedi_dev_to_hba()` converts a sysfs `struct device` to `Scsi_Host` with `class_to_shost()` and then to qedi private context with `iscsi_host_priv()`.
- `port_state_show()` reports `"Online\n"` when `qedi->link_state` is `QEDI_LINK_UP`, otherwise `"Linkdown\n"`.
- `speed_show()` calls `qedi_ops->common->get_link()` and prints the link speed in Gbit units.
- `DEVICE_ATTR_RO(port_state)` and `DEVICE_ATTR_RO(speed)` create read-only attributes.
- `qedi_shost_attr_group` and exported `qedi_shost_groups[]` group those attributes for assignment to `scsi_host_template.shost_groups`.

## Control Flow

When userspace reads the host `port_state` or `speed` sysfs files, the kernel calls the corresponding `*_show()` callback. Each callback resolves qedi context from the host device, reads either cached atomic link state or live QED link data, formats a short string into the sysfs buffer, and returns the number of bytes written. The group is attached during SCSI host registration through `qedi_host_template` in `qedi_iscsi.c`.

## Dependencies

- Includes qedi internal headers: `qedi.h`, `qedi_gbl.h`, `qedi_iscsi.h`, and `qedi_dbg.h`.
- Depends on libiscsi host-private storage via `iscsi_host_priv()`.
- Depends on global `qedi_ops` and QED common link query support.
- Uses kernel sysfs device attribute APIs and SCSI host device conversion helpers.

## Integration Points

- `qedi_iscsi.c` references `qedi_shost_groups` in `qedi_host_template`.
- `qedi_main.c` updates `qedi->link_state` in link callbacks and initializes QED common operations used by `speed_show()`.
- Userspace monitoring tools can read these attributes under the SCSI host device to determine adapter link availability and negotiated speed.

## Risks

- `speed_show()` assumes `qedi_ops` and `qedi->cdev` are valid while the sysfs file is readable; teardown ordering must remove the host before QED resources vanish.
- `sprintf()` is safe for the small constant strings here, but sysfs style generally favors `sysfs_emit()` in newer kernel code.
- Link speed is divided by 1000 and printed as an integer Gbit value, so sub-Gbit or unusual speeds would be rounded down.
- `port_state_show()` only distinguishes `QEDI_LINK_UP` from everything else; transient or unknown states are reported as link down.

## Test and Build Signals

- Build coverage requires qedi sysfs declarations to match the extern used by the host template.
- Runtime validation should read `port_state` and `speed` after probe, link up/down events, and during module removal.
- Teardown tests should ensure sysfs reads cannot race with freed QED common device state.
