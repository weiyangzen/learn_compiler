# Research: sources/linux/drivers/virt/acrn/hypercall.h

## Purpose
This header defines ACRN hypercall IDs and inline wrappers used by HSM code to communicate with the ACRN hypervisor.

## Important APIs/Data Structures
It defines `_HC_ID()`, `HC_ID`, category base constants, and hypercall IDs for Service VM CPU removal, VM lifecycle, vCPU register setup, MSI/IRQ operations, I/O request buffer and completion, memory-region setup, virtual/MMIO/PCI device assignment, pass-through interrupt configuration, and PM CPU state queries. Inline wrappers call `acrn_hypercall1()` or `acrn_hypercall2()` with typed argument counts.

## Control Flow
There is no independent runtime flow beyond inline function invocation. Callers prepare guest/service physical addresses or IDs and call wrappers such as `hcall_create_vm()`, `hcall_start_vm()`, `hcall_set_ioreq_buffer()`, `hcall_set_memory_regions()`, `hcall_assign_pcidev()`, or `hcall_get_cpu_state()`, which immediately issue the architecture hypercall.

## Dependencies
The header depends on `<asm/acrn.h>` for `acrn_hypercall1/2` and ACRN architecture definitions. It is included by `acrn_drv.h` and used by HSM/ioevent-related components.

## Integration Points
`hsm.c` calls these wrappers while servicing userspace ioctls. Memory, I/O request, PCI, and irqfd components use the same wrappers to configure hypervisor state.

## Risks
The ID encoding must match the hypervisor ABI exactly. Wrappers accept raw `u64` physical addresses/IDs and perform no validation, so callers must ensure buffers are allocated, pinned, and addressable by the hypervisor. ABI drift between kernel and hypervisor would cause silent functional failures.

## Test/Build Signals
Build validation is successful inclusion by ACRN objects. Runtime validation requires each ioctl path receiving expected hypervisor return codes for create/start/pause/reset/destroy, device assignment, memory mapping, I/O request setup, and PM state queries.
