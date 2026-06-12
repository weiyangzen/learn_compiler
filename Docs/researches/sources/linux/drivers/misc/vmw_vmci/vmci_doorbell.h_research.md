# Research: sources/linux/drivers/misc/vmw_vmci/vmci_doorbell.h

## Purpose
`vmci_doorbell.h` declares the private doorbell interface used by context, host, and guest VMCI code. It defines ioctl/checkpoint data structures and internal APIs for notification delivery and guest notification bitmap handling.

## Important APIs/Data Structures
- `struct vmci_dbell_notify_resource_info` is the host ioctl structure for resource notification, creation, and destruction.
- `struct dbell_cpt_state` is checkpoint state for doorbell mappings and is explicitly layout-sensitive.
- `vmci_dbell_host_context_notify()` fires a host doorbell endpoint.
- `vmci_dbell_get_priv_flags()` returns endpoint privilege flags for access checks.
- `vmci_dbell_register_notification_bitmap()` registers guest notification bitmap backing with the hypervisor.
- `vmci_dbell_scan_notification_entries()` scans a bitmap and fires callbacks.

## Control Flow
The header establishes the data passed between `/dev/vmci` ioctl code, context notification code, and the doorbell implementation. The checkpoint structure is copied as-is to checkpoint state, so restore compatibility depends on keeping its layout stable.

## Dependencies
It includes VMCI definitions/types and depends on `vmci_driver.h` for cross-module declarations. The implementation uses datagram and resource modules, but those are not exposed directly here.

## Integration Points
- `vmci_host.c` uses `struct vmci_dbell_notify_resource_info` for `IOCTL_VMCI_NOTIFY_RESOURCE`.
- `vmci_context.c` uses privilege lookup and host-context notify functions.
- `vmci_guest.c` uses bitmap registration and scanning during PCI setup and interrupt handling.
- Checkpoint code in `vmci_context.c` emits `struct dbell_cpt_state` arrays.

## Risks
- `struct dbell_cpt_state` cannot be changed without breaking checkpoint compatibility.
- Action/resource numeric values are interpreted by host ioctl code, so additions require version/compatibility care.
- Header includes through `vmci_driver.h` can propagate dependencies into broad VMCI compilation units.

## Test/Build Signals
- Build catches declaration drift between doorbell users and implementation.
- ABI tests should include checkpoint get/restore for doorbell state and `IOCTL_VMCI_NOTIFY_RESOURCE` create/destroy/notify paths.
