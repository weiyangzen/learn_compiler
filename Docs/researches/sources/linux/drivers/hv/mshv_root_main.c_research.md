# Research: sources/linux/drivers/hv/mshv_root_main.c

## Purpose
This is the main MSHV root partition driver. It registers `/dev/mshv`, creates and destroys guest partitions and VP file descriptors, dispatches ioctls, runs VPs under Hyper-V or root scheduler modes, manages guest memory registration, and wires module initialization around SynIC, debugfs, irqfd, scheduler, and hypervisor capability setup.

## Important APIs/Data Structures
- File operations: `mshv_dev_fops`, `mshv_partition_fops`, and `mshv_vp_fops`.
- Global state: `struct mshv_root mshv_root`, `enum hv_scheduler_type hv_scheduler_type`, root-scheduler per-CPU input/output buffers.
- Core ioctls: `MSHV_CREATE_PARTITION`, `MSHV_INITIALIZE_PARTITION`, `MSHV_SET_GUEST_MEMORY`, `MSHV_CREATE_VP`, `MSHV_RUN_VP`, VP state get/set, irqfd/ioeventfd, MSI routing, GPA access bitmap, and root hypercall passthrough.
- Lifetime helpers: partition refcounting, partition hash insertion/removal, VP stats mapping, debugfs hooks, and destroy paths.

## Control Flow
Module init verifies parent-partition context, registers the misc device, initializes SynIC, retrieves VMM capabilities and scheduler type, sets up root-scheduler per-CPU pages when needed, initializes debugfs and irqfd cleanup work, then installs `mshv_isr()`.

Device ioctl creates a partition by validating creation flags, allocating `mshv_partition`, calling `hv_call_create_partition()`, adding it to the RCU hash, initializing async-hypercall state, and returning an anon inode fd. Partition ioctls initialize the partition, map/unmap memory, create VPs, update interrupt/eventfd state, or invoke passthrough hypercalls. VP ioctls run a VP, get/set VP state, or passthrough safe hypercalls.

VP run chooses root scheduler or hypervisor scheduler. Root scheduler dispatches with `HVCALL_DISPATCH_VP`, handles blocked/ready states, interrupt-vector scanning, guest-mode work, and GPA intercept refaulting. Hypervisor scheduler clears suspend registers and waits for SynIC kicks.

## Dependencies
The file depends on Linux module, fs, miscdevice, anon inode, memory-management, CPU hotplug, reboot/kexec/panic, Hyper-V architecture APIs, eventfd, common helpers, root structures, hypercall wrappers, region management, debugfs, irq routing, and SynIC.

## Integration Points
It is the central caller of all other MSHV files in this subset. SynIC wakes VPs and completes async hypercalls by looking up partitions created here. Regions serve memory ioctls and GPA intercepts. Eventfd and IRQ files handle interrupt-related partition ioctls. Debugfs mirrors partition/VP lifecycle.

## Risks
The driver has several sensitive lifetimes: partition fd refs versus VP fd refs, RCU hash removal versus ISR lookup, root-scheduler signal draining before teardown, mapped state-page cleanup, and memory-region host-access restoration. Passthrough hypercalls rely on a strict allowlist because input partition ID is overwritten. User memory registration must distinguish RAM, movable RAM, MMIO, and encrypted-partition constraints correctly.

## Test/Build Signals
Build signals include module metadata, `module_init()`/`module_exit()`, architecture conditionals, and scheduler root CPUHP registration. Runtime signals include `/dev/mshv` registration, successful partition/VP fd creation, VP run tracepoints, debugfs population, irqfd/ioeventfd ioctls, memory map/unmap flows, and clean module exit without lingering ports or stats mappings.
