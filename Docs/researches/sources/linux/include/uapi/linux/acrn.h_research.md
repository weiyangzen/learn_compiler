# Research: sources/linux/include/uapi/linux/acrn.h

## Purpose
`acrn.h` defines the `/dev/acrn_hsm` userspace ABI for the ACRN Hypervisor Service Module. It exposes VM lifecycle, vCPU state, I/O request handling, memory mapping, device passthrough, interrupt injection, virtual devices, CPU power-state queries, and eventfd/irqfd integration.

## Important APIs/Data Structures
Key records include `acrn_io_request` and `acrn_io_request_buffer`, `acrn_ioreq_notify`, `acrn_vm_creation`, register blocks `acrn_gp_regs`, `acrn_descriptor_ptr`, `acrn_regs`, and `acrn_vcpu_regs`, memory mappings `acrn_vm_memmap`, passthrough records `acrn_ptdev_irq`, `acrn_pcidev`, `acrn_mmiodev`, virtual-device `acrn_vdev`, MSI `acrn_msi_entry`, power-state records, `acrn_ioeventfd`, and `acrn_irqfd`. Ioctls use `ACRN_IOCTL_TYPE` and cover create/destroy/start/pause/reset VM, set vCPU registers, memory segments, passthrough devices, and notification.

## Control Flow
A manager creates a VM, sets memory mappings and vCPU registers, optionally assigns devices and ioeventfd/irqfd bindings, starts the VM, services I/O requests that move through FREE, PENDING, PROCESSING, COMPLETE, and FREE states, notifies completions, and tears down resources.

## Dependencies
The header depends on `linux/types.h` and uses fixed little-endian register fields for direct hypervisor consumption.

## Integration Points
It integrates userspace device models and VM managers with the ACRN hypervisor through HSM ioctls and shared I/O request pages.

## Risks
Many structures are passed directly to the hypervisor, so padding, reserved fields, endianness, and alignment are critical. I/O request state transitions require atomic/barrier discipline. Device passthrough and memory mapping fields are security-sensitive.

## Test/Build Signals
Signals include UAPI include tests, ioctl-number stability, structure-size/alignment checks, VM lifecycle tests, I/O emulation state-machine tests, passthrough validation, and error-path tests for reserved fields and invalid mappings.
