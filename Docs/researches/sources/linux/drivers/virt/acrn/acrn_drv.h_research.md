# Research: sources/linux/drivers/virt/acrn/acrn_drv.h

## Purpose
This header defines the private shared interfaces and core state for the ACRN Hypervisor Service Module. It ties ioctl-facing HSM code to VM lifecycle, memory mapping, I/O request clients, ioeventfd, and irqfd components.

## Important APIs/Data Structures
Key structures are `vm_memory_region_op`, `vm_memory_region_batch`, `vm_memory_mapping`, `acrn_ioreq_buffer`, `acrn_ioreq_range`, `acrn_ioreq_client`, and `acrn_vm`. It defines constants such as `ACRN_NAME_LEN`, `ACRN_MEM_MAPPING_MAX`, `ACRN_INVALID_VMID`, VM flags, and I/O client flags. It declares `acrn_dev`, global VM list/lock, VM/memory APIs, I/O request APIs, MSI injection, ioeventfd APIs, and irqfd APIs.

## Control Flow
The header has no runtime control flow. It establishes the data ownership model: one `acrn_vm` carries VM identity, vCPU count, memory mappings, I/O request buffer/client lists, monitor page, ioeventfd list/client, and irqfd state. Function declarations define the call graph used by `hsm.c` and `ioeventfd.c`.

## Dependencies
It depends on public ACRN UAPI definitions from `<linux/acrn.h>`, miscdevice support, device logging, Linux list/lock/page types through included headers, and local `hypercall.h`.

## Integration Points
`hsm.c` uses the VM and operation declarations to service `/dev/acrn_hsm` ioctls. `ioeventfd.c` uses `acrn_vm`, `acrn_ioreq_client`, and range-management APIs. Other linked ACRN components implement the declarations outside this listed subset.

## Risks
The header is a central internal ABI; changing structure fields affects multiple ACRN objects. Fixed limits such as `ACRN_MEM_MAPPING_MAX` can reject large VM configurations. Many function declarations rely on components not visible in this work item, so integration must be validated at full ACRN build time.

## Test/Build Signals
Build validation is successful compilation of all ACRN component objects against the shared declarations. Runtime validation includes VM create/destroy, memory mapping, I/O client creation, ioeventfd/irqfd configuration, and interrupt injection paths.
