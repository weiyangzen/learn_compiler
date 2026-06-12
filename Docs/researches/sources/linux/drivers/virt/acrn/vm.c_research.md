# Research: sources/linux/drivers/virt/acrn/vm.c

## Purpose
Owns ACRN user-VM lifetime and MSI injection helper logic. It creates VMs via hypercall, initializes per-VM subsystems, tracks active VMs globally for ioreq dispatch, and tears down resources in a defined order.

## Important APIs/Data Structures
Exports `acrn_vm_create()`, `acrn_vm_destroy()`, and `acrn_msi_inject()`. Global `acrn_vm_list` and `acrn_vm_list_lock` provide the VM registry scanned by ioreq work. Per-VM fields initialized here include `vmid`, `vcpu_num`, `regions_mapping_lock`, `ioreq_clients`, and `ioreq_clients_lock`.

## Control Flow
`acrn_vm_create()` calls `hcall_create_vm()`, initializes locks/lists, sets VM identity, initializes the ioreq buffer, adds the VM to `acrn_vm_list`, and initializes ioeventfd/irqfd support. `acrn_vm_destroy()` idempotently marks the VM destroyed, calls `hcall_destroy_vm()`, removes it from the global list, deinitializes ioeventfd, irqfd, and ioreq state, drops monitor page references, unmaps all RAM, and invalidates the VMID. `acrn_msi_inject()` allocates an MSI payload, calls `hcall_inject_msi()`, and frees the payload.

## Dependencies
Depends on ACRN hypercalls, shared `acrn_drv.h` VM definitions, `acrn_ioreq_*`, `acrn_irqfd_*`, `acrn_ioeventfd_*`, and `acrn_vm_all_ram_unmap()`. Uses Linux rwlocks, mutexes, lists, page references, and atomic flag bits.

## Integration Points
This file is the lifetime hub for the ACRN driver subset. Ioreq dispatch depends on `acrn_vm_list`; irqfd depends on `acrn_msi_inject()`; memory management depends on VM destruction invoking the RAM unmap cleanup. Userspace VM creation ioctls likely allocate/fill `struct acrn_vm` and call these helpers.

## Risks
Subsystem initialization failures are only partly unwound: if `acrn_ioreq_init()` fails, the VM is destroyed and invalidated, but later init failures for ioeventfd/irqfd are not checked in this file. Destroy ordering matters because ioreq dispatch scans the global list asynchronously. `acrn_msi_inject()` may run in interrupt context and uses `GFP_ATOMIC`.

## Test/Build Signals
Builds with the ACRN driver. Runtime validation should cover successful VM lifecycle, ioreq init failure, repeated destroy calls, MSI injection from irqfd, and concurrent destroy while ioreq work is active.
