# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_topology.c

## Purpose

This file maintains the KFD HSA topology model and publishes it through sysfs. It creates CPU and GPU topology nodes from virtual CRAT data, augments CRAT-derived properties with AMDGPU runtime information, tracks device arrival/removal, builds memory/cache/io-link/p2p/perf sysfs trees, exposes lookup/enumeration helpers, and updates advertised SVM/debug/RAS capabilities.

## Important APIs and Data Structures

- Global `topology_device_list` stores `struct kfd_topology_device` entries, protected by `topology_lock`.
- Global `sys_props` stores `struct kfd_system_properties`, including device count, generation count, platform IDs, and topology kobjects.
- Public functions include topology lookup by proximity domain or GPU id, `kfd_device_by_id()`, `kfd_create_topology_device()`, `kfd_release_topology_device_list()`, `kfd_topology_init()`, `kfd_topology_shutdown()`, `kfd_topology_add_device()`, `kfd_topology_remove_device()`, device count/enumeration helpers, NUMA APIC lookup, debugfs dump helpers, and `kfd_update_svm_support_properties()`.
- Sysfs show paths render system, node, memory bank, cache, io-link, p2p-link, and perf properties using custom `kobj_type` and `sysfs_ops`.
- Topology entries contain `kfd_node_properties`, `kfd_mem_properties`, `kfd_cache_properties`, `kfd_iolink_properties`, `kfd_perf_properties`, and kobject/attribute handles.

## Control Flow

Initialization creates a virtual CPU CRAT image, parses it into a temporary topology list, moves entries into the live list under the write lock, builds `/sys/.../topology`, increments the generation count, derives platform properties, and augments CPU memory data with DMI information.

GPU addition first tries to assign a `struct kfd_node` to an existing GPU-capable topology entry. If none exists, `kfd_topology_add_device_locked()` creates and parses a GPU VCRAT, moves it into the live list, assigns the GPU, fills cache info, and refreshes sysfs. After unlocking, `kfd_topology_add_device()` generates a unique GPU id, creates indirect and optional peer links, fills name, PCI IDs, clock, render minor, SDMA, GWS, CP queue, RAS, SVM, coherent host access, doorbell, debug, and queue save/restore properties, then logs and notifies arrival.

Sysfs update removes all node entries and rebuilds them from the live list. Each node gets `gpu_id`, `name`, `properties`, and subdirectories for memory banks, caches, io links, p2p links, and perf groups. Removal deletes the node entry, frees the topology device, decrements device count, renumbers proximity domains and links after the removed node, bumps generation, and rebuilds sysfs.

P2P and io-link augmentation starts from CRAT links, sets enabled/no-atomic/non-coherent flags, derives recommended SDMA engines, creates indirect CPU-to-GPU routes, and, when enabled, adds peer GPU routes if AMDGPU says peer access is available. Cache augmentation builds L1/L2/L3 cache entries from GPU cache info and CU bitmaps, including XCC and memory partition handling.

## Dependencies

The file depends on Linux list, kobject/sysfs, PCI, ACPI/DMI, cpufreq, cpumask, CRC16, locks, and debugfs seq_file support. Internal KFD dependencies include CRAT creation/parsing, queue manager debug hooks, KFD debug capability helpers, SVM support detection, and device-group permission checks. AMDGPU dependencies provide ASIC names, PCI fields, graphics CU/cache configuration, local memory info, clocks, RAS state, XGMI, BAR and peer-access checks, render minors, and partition mode.

## Integration Points

KFD module lifecycle calls `kfd_topology_init()` and `kfd_topology_shutdown()`. KFD GPU discovery/removal calls add/remove. User-mode runtimes consume the sysfs topology tree and generation id. KFD process and queue code use GPU id lookup and topology enumeration. Debugfs uses the topology list to print HQD and runlist state. SVM registration updates topology capabilities through `kfd_update_svm_support_properties()`.

## Risks

The topology list and sysfs tree must stay synchronized under `topology_lock`; failed sysfs rebuilds can force topology sysfs release. Removal renumbers proximity domains and all links, so stale userspace snapshots must use the generation id. GPU id generation uses a 16-bit CRC and collision probing; it must remain unique among live GPUs. P2P/link allocation errors can leave partially added links. Sysfs show paths also mutate capability fields for watchpoints and queues, so reads are not purely observational.

## Test and Build Signals

Build coverage requires KFD CRAT, AMDGPU, sysfs, and optional debugfs/P2P configuration paths. Runtime signals include a valid topology sysfs tree after init, generation count changes after add/remove/SVM updates, correct node numbering and link renumbering after removal, populated GPU properties matching PCI/AMDGPU data, cache entries matching CU masks, debugfs HQD/runlist output, and no kobject leaks across repeated device add/remove.
