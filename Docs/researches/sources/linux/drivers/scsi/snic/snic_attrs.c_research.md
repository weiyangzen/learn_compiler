# Research: sources/linux/drivers/scsi/snic/snic_attrs.c

## Purpose
This file exposes simple SCSI host sysfs attributes for the `snic` driver: symbolic adapter name, driver state, driver version, and link state.

## Important APIs/Data Structures
The file defines four read-only `DEVICE_ATTR()` entries and groups them into `snic_host_groups[]`, which is referenced by `snic_host_template.shost_groups`. The show callbacks use `class_to_shost()`, `shost_priv()`, `snic_get_state()`, `snic_state_str`, `SNIC_DRV_VERSION`, and `svnic_dev_link_status()`.

## Control Flow
Each sysfs read maps the device to `struct Scsi_Host`, then to `struct snic`, formats one field with `sysfs_emit()`, and returns the string length. Link-state reads refresh the link status for DAS transport before reporting "Link Up" or "Link Down".

## Dependencies
The file depends on `snic.h` for driver structures, state strings, version constants, and vNIC link helpers. It depends on SCSI host class sysfs wiring through the host template.

## Integration Points
`snic_main.c` installs this attribute group into new SCSI hosts. Userspace reads these files under the SCSI host device in sysfs for basic driver and link diagnostics.

## Risks
`snic_show_state()` indexes `snic_state_str` directly with `snic_get_state()` instead of using `snic_state_to_str()`, so corrupted or out-of-range state would risk an invalid array access. Link-state reads can perform MMIO-backed notification-buffer reads via `svnic_dev_link_status()`.

## Test/Build Signals
Build verifies `snic_host_groups[]` linkage. Runtime signals are presence and readability of `snic_sym_name`, `snic_state`, `drv_version`, and `link_state` under each `snic` SCSI host.
