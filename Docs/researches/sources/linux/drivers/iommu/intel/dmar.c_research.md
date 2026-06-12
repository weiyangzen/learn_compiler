# Research: sources/linux/drivers/iommu/intel/dmar.c

## Purpose

`dmar.c` implements Intel DMAR table discovery, DRHD resource registration, device-scope maintenance, IOMMU register mapping, queued invalidation, fault interrupt handling, and ACPI DMAR hotplug. It is the bridge between firmware-reported VT-d units and the rest of the Intel IOMMU driver.

The file is used by both DMA remapping and interrupt remapping. It owns global DRHD state and exposes operations that `iommu.c`, IRQ remapping, PRQ, PMU, and cache-invalidation code depend on.

## Important APIs/Data Structures

`dmar_global_lock` protects global DMAR state in process context, while RCU protects readers in interrupt or debug paths. `dmar_drhd_units` is the global list of remapping hardware units.

`struct dmar_res_callback` is the generic ACPI DMAR resource walker dispatch table. It maps DMAR structure types to callback functions and controls whether unhandled entries are ignored and whether entries are printed.

Device scope helpers operate on `struct dmar_dev_scope` arrays: `dmar_alloc_dev_scope()`, `dmar_free_dev_scope()`, `dmar_insert_dev_scope()`, and `dmar_remove_dev_scope()`. Hotplug and initial device enumeration both use `struct dmar_pci_notify_info` to match PCI paths against firmware scopes.

IOMMU lifecycle helpers include `alloc_iommu()`, `free_iommu()`, `map_iommu()`, and `unmap_iommu()`. They allocate `struct intel_iommu`, reserve and map MMIO registers, read capabilities, allocate sequence IDs, initialize locks and ID allocators, and register IOMMU devices when hot-added after the driver is enabled.

Queued invalidation is represented by `struct q_inval` and `struct qi_desc`. Public invalidation APIs include `dmar_enable_qi()`, `dmar_disable_qi()`, `dmar_reenable_qi()`, `qi_submit_sync()`, `qi_global_iec()`, `qi_flush_context()`, `qi_flush_iotlb()`, `qi_flush_dev_iotlb()`, `qi_flush_piotlb_all()`, `qi_flush_dev_iotlb_pasid()`, and `qi_flush_pasid_cache()`.

Fault handling APIs include `dmar_set_interrupt()`, `enable_drhd_fault_handling()`, MSI mask/unmask/write helpers, and the IRQ handler `dmar_fault()`. `dmar_platform_optin()` is exported for other kernel code to query the platform opt-in flag.

## Control Flow

Early detection runs through `detect_intel_iommu()`. It takes `dmar_global_lock`, detects the ACPI DMAR table, validates DRHD register addresses, marks the platform as having an IOMMU when policy allows it, installs `intel_iommu_init` and shutdown hooks, releases the ACPI table, and unlocks.

Full table parsing starts in `dmar_table_init()`, which calls `parse_dmar_table()` once. `parse_dmar_table()` reacquires the DMAR table, optionally switches to the tboot-protected copy, validates host address width, then walks all remapping entries through `dmar_walk_dmar_table()`. DRHD entries are parsed by `dmar_parse_one_drhd()`, which allocates a `dmar_drhd_unit`, copies the firmware header, extracts address/segment/register size/include-all flags, allocates scope slots, allocates/maps the corresponding `intel_iommu`, and registers the unit in the global list.

Device scope initialization runs in `dmar_dev_scope_init()`. It resolves ACPI namespace scopes, then iterates all existing PCI devices, builds `dmar_pci_notify_info`, inserts matching devices into DRHD/RMRR/ATSR/SATC scope arrays, notifies the Intel IOMMU core through `dmar_iommu_notify_scope_dev()`, and notifies IRQ remapping through `intel_irq_remap_add_device()`. After boot, `dmar_pci_bus_notifier()` handles PCI add/remove events under `dmar_global_lock`.

Queued invalidation setup begins in `dmar_enable_qi()`. It allocates the `q_inval`, allocates a 4 KiB or 8 KiB descriptor ring depending on scalable mode, allocates status slots, initializes the queue lock, and calls `__dmar_enable_qi()` to program IQA/IQT and set `DMA_GCMD_QIE`. `qi_submit_sync()` serializes submissions under `qi->q_lock`, waits for enough free slots, copies descriptors into the ring, appends a wait descriptor, writes the hardware tail, polls for completion, checks and recovers queue faults, frees descriptor statuses, and records latency metrics when enabled.

Fault handling uses `dmar_set_interrupt()` to allocate a DMAR hardware IRQ and request `dmar_fault()`. The handler reads `DMAR_FSTS_REG`, walks primary fault records, decodes DMA or interrupt-remapping fault reasons, clears fault bits, drops the register lock before detailed logging, and calls `dmar_fault_dump_ptes()` for DMA faults when debug support is available.

Hotplug uses ACPI `_DSM` methods. `dmar_device_hotplug()` locates a handle with DMAR `_DSM` support, takes `dmar_global_lock`, and calls either `dmar_hotplug_insert()` or `dmar_hotplug_remove()`. Insert validates and parses DRHD entries, parses RHSA and ATSR resources, adds the hardware to IRQ and DMA remapping, and rolls back parsed resources on failure. Remove checks ATSR/DRHD resources are unused, disables IRQ and DMA remapping for the unit, then releases parsed structures.

Late cleanup is handled by `dmar_free_unused_resources()`, which frees parsed DRHD resources if neither IRQ remapping nor Intel IOMMU DMA remapping is in use.

## Dependencies

The file depends on ACPI DMAR definitions, PCI core enumeration and bus notifier APIs, x86 IOMMU detection hooks, tboot, DMI reporting, IRQ/MSI support, RCU, rwsems, IDA allocation, MMIO accessors, and NUMA proximity parsing.

Internal Intel dependencies include `iommu.h` for registers, capabilities, descriptors, and `struct intel_iommu`; `../irq_remapping.h` for IRQ remapping state and hotplug; `../iommu-pages.h` for page allocation; `perf.h` for latency accounting; `trace.h` for queued invalidation tracing; and `perfmon.h` for IOMMU PMU allocation/registration.

It calls into `iommu.c` for `intel_iommu_init()`, `intel_iommu_shutdown()`, `dmar_iommu_hotplug()`, `dmar_iommu_notify_scope_dev()`, `iommu_calculate_agaw()`, `iommu_calculate_max_sagaw()`, and `device_rbtree_find()`.

## Integration Points

`detect_intel_iommu()` wires the Intel IOMMU driver into the x86 initialization path. `dmar_table_init()` and `dmar_dev_scope_init()` are called by `intel_iommu_init()` to populate the global hardware and device-scope model.

Queued invalidation functions are used by context, IOTLB, PASID, device-TLB, interrupt-entry-cache, PRQ, SVA, and nested translation paths. The function pointers in `iommu->flush` can be assigned to queued invalidation wrappers or register-based invalidation fallbacks in `iommu.c`.

Fault interrupt helpers integrate with suspend/resume, CPU-local interrupt setup, DMAR debug dumping, and page request handling. MSI write/mask/unmask callbacks program the VT-d fault, page request, or performance interrupt registers depending on the IRQ.

Hotplug integrates with ACPI device add/remove and calls into both interrupt-remapping and DMA-remapping hotplug handlers. Device scope notifications also feed RMRR/ATSR/SATC state in `iommu.c`.

## Risks

Firmware input is a primary risk. The parser checks zero-length entries, entries extending past the table, invalid host address width, invalid DRHD addresses, all-ones MMIO capability reads, non-NUL ANDD names, and invalid RMRR ranges in cooperating code, but malformed ACPI tables still drive allocation, MMIO mapping, and device matching.

Global state has mixed synchronization requirements. Process-context writers must hold `dmar_global_lock`; interrupt/debug paths may rely on RCU. Scope arrays store RCU-protected device pointers and require `synchronize_rcu()` before dropping references. Any new path must preserve those lifetime rules.

Queued invalidation is hardware-facing and uses busy polling with interrupts disabled while holding `qi->q_lock` in parts of the wait loop. Error recovery handles IQE, ITE, and ICE faults, may retry on `-EAGAIN`, and checks device presence for timeout recovery. Regressions here can deadlock invalidation, lose cache coherency, or leave stale translations.

`IOMMU_WAIT_OP()` panics on timeout. This is appropriate for severe VT-d hardware malfunction in existing code but means incorrect command/status sequencing can be catastrophic.

Hotplug rollback spans DRHD, RHSA, ATSR, IRQ remapping, and DMA remapping resources. Partial failure paths must keep list membership, RCU lifetime, MMIO mapping, IRQ allocation, and PMU/sysfs registration consistent.

## Test/Build Signals

Build coverage should include `CONFIG_INTEL_IOMMU`, `CONFIG_IRQ_REMAP`, `CONFIG_ACPI_NUMA`, IOMMU PMU support, and configurations without optional IRQ remapping. The file is sensitive to ACPI, PCI, MSI, and x86 IOMMU header API changes.

Boot-time signals include `DMAR:` log lines showing host address width, DRHD base addresses, capability registers, and successful Intel VT-d initialization. Negative-path tests include no DMAR table, malformed DMAR entries, invalid DRHD MMIO, and disabled IOMMU policy.

Runtime signals include successful PCI hot-add/hot-remove scope updates, stable queued invalidation under DMA map/unmap pressure, fault interrupt logging with decoded reasons, and successful suspend/resume re-enabling of queued invalidation through `dmar_reenable_qi()`.

Hotplug validation should exercise `_DSM` insert/remove resources and rollback after injected failures. Queued invalidation validation should cover both register-based fallback and QI-enabled paths, scalable-mode descriptor width, and device-TLB timeout behavior.
