# Research: sources/linux/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.c

## Purpose

This file is the main Linux IOMMU driver for Arm SMMUv3 hardware. It owns platform probe and removal, hardware feature discovery, command/event/PRI queue setup, stream table and context descriptor programming, domain allocation, map/unmap invalidation, device attach, ATS/PASID/IOPF coordination, dirty tracking hooks, and the `iommu_ops` interface exported to the kernel IOMMU core.

## Important APIs/Data Structures

- `arm_smmu_ops` is the central IOMMU core vtable. It supplies identity and blocked domains, device probe/release, domain allocation, page-response handling, reserved regions, viommu/iommufd hooks, and paging-domain operations.
- `arm_smmu_device` is the per-SMMU state container used throughout the file. The code fills its MMIO bases, queue state, feature flags, options, ASID/VMID sizes, stream table configuration, IRQ numbers, stream rbtree, and implementation hooks.
- `arm_smmu_master` represents a device using the SMMU. It owns sorted stream IDs, context descriptor tables, PASID/ATS/stall state, invalidation scratch storage, and optional virtual-master state.
- `arm_smmu_domain` represents S1, S2, or SVA translation state. It contains io-pgtable operations, ASID or VMID data, attached-device tracking, cache-coherency flags, and an RCU-protected invalidation array.
- `arm_smmu_cmdq_issue_cmdlist()` is the core command submission primitive. Helpers build command queue entries, batch invalidations, wait for `CMD_SYNC`, and handle command queue errors.
- `arm_smmu_write_entry()` is the shared STE/CD update engine. It sequences multi-qword entries to avoid hardware observing corrupt descriptors and exports KUnit-visible helpers for used-bit and safe-update logic.

## Control Flow

- Driver startup enters `arm_smmu_device_probe()`. It parses DT or ACPI properties, optionally replaces the base object through implementation probing, maps MMIO pages, records IRQs, probes hardware ID registers, initializes queues and stream tables, installs RMR bypass STEs, resets/enables the hardware, and registers the IOMMU device.
- Hardware probing in `arm_smmu_device_hw_probe()` reads IDR registers to derive table formats, endianness, PRI/ATS/MSI/stall/translation features, ASID and VMID widths, queue sizes, SID/SSID widths, range-invalidation support, dirty-bit support, page-size support, output-address size, nesting support, and erratum-driven feature masks.
- Queue initialization allocates command, event, and optional PRI queues with coherent DMA memory. Reset then writes CR1/CR2, stream table base registers, queue base/producer/consumer registers, invalidates cached configuration and TLB state, enables queues, configures IRQs, and finally enables the SMMU.
- Device probe through `arm_smmu_probe_device()` allocates a master, inserts stream IDs into the SMMU rbtree, initializes needed L2 stream-table pages, enables PCI PASID preparation where available, derives SSID limits, and marks stall support.
- Domain allocation chooses S1 or S2 based on flags and hardware capability, builds an Arm LPAE io-pgtable, allocates ASID or VMID identifiers, and exposes map/unmap/iova-to-phys operations through the IOMMU domain callbacks.
- Device attachment runs as a three-phase sequence: `arm_smmu_attach_prepare()` builds new and old invalidation arrays and sequences ATS disable if needed; the attach path writes CDs and/or STEs; `arm_smmu_attach_commit()` finalizes ATS/ATC invalidation and removes old-domain tracking.
- Runtime fault handling consumes event queue entries in `arm_smmu_evtq_thread()`, decodes SMMU fault records, reports stall faults through IOPF, reports virtual SMMU events for nested use, or dumps unhandled faults. PRI entries are denied by `arm_smmu_priq_thread()` unless higher-level page-request handling uses the event path.

## Dependencies

- The file depends on kernel IOMMU, io-pgtable, DMA-IOMMU, PCI ATS/PASID/PRI, IOPF, MSI, DT, ACPI/IORT, platform device, rbtree, sort, xarray, IDA, RCU, interrupt, and MMIO helpers.
- `arm-smmu-v3.h` supplies all register definitions, descriptor bitfields, queue structures, domain/master/device structures, implementation hooks, SVA and iommufd declarations, and Tegra241 CMDQV probe declarations.
- Optional SVA and iommufd functions are compiled through config-guarded declarations in the header. The base file calls those hooks without owning their implementations.
- The Tegra241 CMDQV companion integrates via `ARM_SMMU_OPT_TEGRA241_CMDQV`, `impl_dev`, and `arm_smmu_impl_ops` methods such as `get_secondary_cmdq`, `init_structures`, `device_reset`, `hw_info`, and `vsmmu_init`.

## Integration Points

- The platform driver is named `arm-smmu-v3`, matches `arm,smmu-v3`, and registers through `module_driver()`.
- The IOMMU core reaches the driver through `arm_smmu_ops`, especially `probe_device`, `domain_alloc_paging_flags`, `attach_dev`, `set_dev_pasid`, `map_pages`, `unmap_pages`, `iotlb_sync`, and dirty-tracking callbacks.
- PCI integration covers ATS enable/disable, PASID enable/disable, PRI capability, PCI grouping, and IOMMU_CAP reporting.
- Firmware integration covers DT `#iommu-cells`, SMMU option properties, `dma-coherent`, Tegra CMDQV phandles, ACPI IORT model flags, HTTU/coherency overrides, and RMR reserved-memory bypass entries.
- Fault and virtualization integration flows through IOPF queues, `iommu_report_device_fault()`, page-response `CMDQ_OP_RESUME`, iommufd viommu operations, and implementation-specific hardware info callbacks.

## Risks

- Command queue insertion is highly concurrency-sensitive. It relies on relaxed atomics, owner ranges, valid maps, shared/exclusive lock state, DMA barriers, and exact `CMD_SYNC` completion ordering.
- STE and CD updates are multi-qword hardware-visible writes. Incorrect used-bit masks, safe-update masks, or sync placement could cause transient invalid descriptors or stale translation behavior.
- Attach sequencing must keep invalidation arrays, domain device lists, STE EATS state, and PCI ATS config in a valid order. Reordering can miss ATC/IOTLB invalidations or expose ATS requests to incompatible STEs.
- RCU invalidation arrays deliberately avoid locks on fast paths. Bugs in merge/unref/purge reference counts can leave stale masters in invalidation sets or remove required ASID/VMID flush coverage too early.
- Feature probing changes behavior based on hardware errata and firmware overrides. Mismatches in IDR interpretation, queue sizing, coherency, or HTTU support can produce boot-time failures or subtle data corruption.
- Event handling is partly best-effort. Unhandled non-stall events are logged and pinned, queue overflow loses events, and missing IRQs are only warned about.

## Test/Build Signals

- Build signal: successful compilation of the `arm-smmu-v3` platform driver requires the header declarations, optional SVA/iommufd stubs, and Tegra CMDQV config guards to line up.
- KUnit signal: exported helpers such as `arm_smmu_write_entry()`, STE/CD make functions, and invalidation array merge/unref/purge functions are explicitly exposed for KUnit.
- Boot signal: expected logs include queue allocation messages, SMMU output address/features, option masks, and warnings for missing optional IRQs or feature overrides.
- Runtime signal: attach/map/unmap paths should issue TLBI and ATC invalidations without `CMD_SYNC timeout`, `CMDQ error`, event queue overflow, or global error reports.
- Hardware signal: successful probe registers `smmu3.%pa` in IOMMU sysfs, enables the SMMU interface, and services event/PRI/global-error IRQs or their MSI equivalents.
