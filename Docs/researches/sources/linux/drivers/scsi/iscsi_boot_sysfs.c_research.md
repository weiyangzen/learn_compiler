# Research: sources/linux/drivers/scsi/iscsi_boot_sysfs.c

## Purpose
Provides helper APIs for exporting firmware-provided iSCSI boot information through sysfs under firmware ksets.

## Important APIs/Data Structures
Defines private `struct iscsi_boot_attr` and uses public `struct iscsi_boot_kobj` and `struct iscsi_boot_kset`. Exported APIs include `iscsi_boot_create_target`, `iscsi_boot_create_initiator`, `iscsi_boot_create_ethernet`, `iscsi_boot_create_acpitbl`, `iscsi_boot_create_kset`, `iscsi_boot_create_host_kset`, and `iscsi_boot_destroy_kset`. Attribute groups cover target, ethernet, initiator, and ACPI table fields.

## Control Flow
Each sysfs file funnels through `iscsi_boot_show_attribute`, checks `CAP_SYS_ADMIN`, maps the attribute to a boot type, and calls the driver-provided `show` callback. Creation allocates a boot kobject, attaches it to the kset, installs the relevant attribute group, emits `KOBJ_ADD`, and links it into the kset list. Destruction walks the list, removes sysfs groups, drops kobject references, unregisters the kset, and frees the wrapper.

## Dependencies
Depends on Linux kobject/kset/sysfs APIs, capabilities, slab allocation, `firmware_kobj`, and `<linux/iscsi_boot_sysfs.h>` callback/data structure definitions.

## Integration Points
Firmware parsers such as iBFT or NIC boot drivers can create a host-specific `iscsi_boot%u` tree and populate target/NIC/initiator/ACPI entries with callback-backed attributes. User space reads these nodes to discover boot-session configuration.

## Risks
Visibility callbacks are mandatory for each attribute group; a NULL `is_visible` would crash. Release ownership is subtle because data is released from the kobject release callback, while sysfs-group creation failure suppresses the release callback. Attribute access is admin-only, which is important because CHAP secrets may be exposed.

## Test/Build Signals
Build with iSCSI boot sysfs support. Validate kset creation/destruction, per-object release callbacks, capability-gated reads, attribute visibility filtering, all four object types, and cleanup after partial creation failure.
