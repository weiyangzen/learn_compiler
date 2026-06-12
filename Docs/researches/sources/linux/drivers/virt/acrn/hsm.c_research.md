# Research: sources/linux/drivers/virt/acrn/hsm.c

## Purpose
This file implements the ACRN Hypervisor Service Module misc device `/dev/acrn_hsm`. It creates one `acrn_vm` per open file, dispatches VM-management ioctls to ACRN hypercalls and internal helpers, exposes a CPU removal sysfs attribute, and registers the HSM only in a privileged ACRN Service VM.

## Important APIs/Data Structures
Important entry points are `acrn_dev_open()`, `acrn_dev_ioctl()`, `acrn_dev_release()`, `remove_cpu_store()`, `hsm_init()`, and `hsm_exit()`. `acrn_fops` binds open/release/unlocked_ioctl. `struct miscdevice acrn_dev` names the device `acrn_hsm` and attaches the sysfs attribute group. Ioctl payloads include ACRN VM creation, vCPU regs, memory maps, MMIO/PCI/vdev/interrupt/MSI data, ioreq notifications, PM state requests, ioeventfd, and irqfd structures.

## Control Flow
Open allocates a VM object with invalid VMID. Ioctl rejects most commands before VM creation, then switches by command: create copies VM creation data, validates reserved fields, calls `acrn_vm_create()`, and copies results back; lifecycle commands call start/pause/reset/destroy hypercalls or helper; register/device/interrupt commands copy user structures and invoke hypercall wrappers; memory map commands call internal memory helpers; monitor pins a user page and passes its physical address; ioreq client commands create/wait/destroy/default-complete; PM state copies a command and delegates to `pmcmd_ioctl()`; ioeventfd/irqfd delegate to config helpers. Release destroys and frees the VM. Module init verifies ACRN hypervisor and privileged-VM CPUID bit, registers miscdevice, and sets up ioreq interrupts.

## Dependencies
The file depends on x86 ACRN CPUID/hypervisor detection, miscdevice, user-copy helpers, page pinning, CPU hotplug APIs, local `acrn_drv.h`, and hypercall wrappers.

## Integration Points
Userspace VMMs interact through `/dev/acrn_hsm` ioctls. Internal ACRN modules provide VM, memory, ioreq, ioeventfd, and irqfd implementations. Sysfs `remove_cpu` bridges Linux CPU hotplug and ACRN Service VM CPU removal hypercall.

## Risks
The code deliberately relies on hypervisor-side validation for many ioctl payload semantics. User-copy and pinned-page lifetime paths are high risk. The viewed source shows a duplicated `sizeof(memmap)))` line in the `ACRN_IOCTL_SET_MEMSEG` case; if present in the actual compilation unit, it is a syntax/build blocker. Destroy is called both by explicit ioctl and release, so helper idempotency matters.

## Test/Build Signals
Build signals are `module_init`, `module_exit`, miscdevice definition, and module metadata. Runtime tests require privileged ACRN Service VM boot, `/dev/acrn_hsm` creation, ioctl coverage for VM lifecycle, memory mapping, ioreq, ioeventfd/irqfd, PM state, and CPU removal error paths.
