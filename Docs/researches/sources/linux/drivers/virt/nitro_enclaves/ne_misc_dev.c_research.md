# Research: sources/linux/drivers/virt/nitro_enclaves/ne_misc_dev.c

## Purpose
Implements the userspace-facing Nitro Enclaves lifetime-management miscdevice. It manages the enclave CPU pool, creates per-enclave anonymous file descriptors, accepts vCPU and hugepage memory resources, starts enclaves, exposes event polling, and releases resources.

## Important APIs/Data Structures
Important entry points are module `ne_init()`/`ne_exit()`, miscdevice ioctl `ne_ioctl()`, enclave-fd ioctl `ne_enclave_ioctl()`, and release/poll handlers `ne_enclave_release()` and `ne_enclave_poll()`. CPU-pool state is held in `struct ne_cpu_pool`; memory merging uses `struct ne_phys_contig_mem_regions`; per-enclave state is `struct ne_enclave`; shared global device refs are in `ne_devs`.

## Control Flow
The module registers the Nitro PCI driver and initializes the CPU-pool mutex. The `ne_cpus` parameter sets a CPU pool after validating online CPUs, same NUMA node, exclusion of CPU0/siblings, full-core selection, and then offlines the pool CPUs. `NE_CREATE_VM` allocates a slot through PCI, creates an anonymous enclave fd, initializes enclave masks/lists, and returns both fd and slot UID. Enclave fd ioctls add vCPUs from the pool, return image load offset, pin and validate hugetlb memory regions, add physical memory regions to the slot, and start the enclave after checking memory/vCPU/full-core requirements.

## Dependencies
Depends on CPU hotplug, topology sibling/core APIs, NUMA, cpumasks, hugeTLB page properties, GUP, anon inodes, miscdevice, poll waitqueues, Nitro UAPI ioctls, and PCI command helper `ne_do_request()`.

## Integration Points
`ne_pci_dev.c` registers the miscdevice once the PCI device is ready and scans the enclave list for out-of-band events. Userspace first configures `ne_cpus`, opens `/dev/nitro_enclaves`, calls `NE_CREATE_VM`, then drives the returned enclave fd with resource/start ioctls.

## Risks
Resource lifetime is complex: CPU pool entries, offline CPUs, pinned hugepages, slot IDs, anon fd refs, and PCI slot state must unwind consistently. Memory registration intentionally does not put pages if some memory was already added to the hypervisor slot and a later add fails. The CPU pool cannot be changed while any enclave exists. `ne_enclave_release()` lock order must match PCI event work to avoid deadlocks.

## Test/Build Signals
Builds into `nitro_enclaves.o`; optional KUnit covers physical region merging. Runtime tests should cover CPU pool parsing and teardown, create/release paths, vCPU allocation by auto and explicit ID, memory validation failures, contiguous physical merge behavior, start precondition failures, event polling, and PCI command failures in each ioctl.
