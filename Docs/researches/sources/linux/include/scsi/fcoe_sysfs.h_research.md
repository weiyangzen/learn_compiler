# Research: sources/linux/include/scsi/fcoe_sysfs.h

## Purpose
`fcoe_sysfs.h` defines sysfs-facing FCoE controller and FCF device structures, state enums, callback template hooks, and registration APIs for exposing FCoE control-plane state through the device model.

## Important APIs/Data Structures
`struct fcoe_sysfs_function_template` contains callback hooks for retrieving LESB counters, setting controller mode/enabled state, and retrieving selected FCF/VLAN state. `enum fip_conn_type`, `enum ctlr_enabled_state`, and `enum fcf_state` describe connection mode, controller enablement, and FCF lifecycle state.

`struct fcoe_ctlr_device` embeds a `struct device`, callback template, FCF list, workqueues, lock, loss timeout, mode, enabled state, and host-order LESB counters. `struct fcoe_fcf_device` embeds a `struct device`, peer list, delete/devloss work, timeout, private pointer, state, fabric/switch identity, FC-MAP, VFID, MAC, priority, FKA period, selection flag, and VLAN ID. APIs add/delete controller and FCF devices and set up/tear down the sysfs subsystem.

## Control Flow
FCoE controller code creates a `fcoe_ctlr_device` under a parent device, then adds discovered FCF devices as children. Sysfs attribute access invokes the callback template to refresh counters or writable settings. Delete paths schedule or perform FCF/controller teardown through the exported delete functions and work items.

## Dependencies
The header depends on Ethernet address length, Linux device model, list/workqueue/mutex primitives through included headers, and FCoE LESB definitions from `fc_fcoe.h`.

## Integration Points
FCoE transport/control code uses these structures to present FIP controller and FCF discovery state to userspace. FIP descriptor fields map into `fcoe_fcf_device` attributes, and LESB counters map from FCoE link statistics into controller attributes.

## Risks
Device parentage is assumed by `fcoe_fcf_dev_to_ctlr_dev()`. Workqueue and devloss timeout handling must avoid use-after-free during delete. Callback implementations must fill host-order display fields correctly and respect locking around controller state changes.

## Test/Build Signals
Build signals include FCoE sysfs implementation resolving all exported setup and device APIs. Runtime signals include controller/FCF devices appearing and disappearing in sysfs, correct selected/VLAN/LESB values, mode/enabled writes taking effect, and devloss/delete work completing cleanly.
