# Research: sources/linux/drivers/irqchip/irq-gic-v3-its.c

## Purpose

This file implements the ARM GICv3 Interrupt Translation Service (ITS) driver. It provides MSI/MSI-X and platform MSI delivery through LPIs, allocates and programs ITS command queues and BASER tables, manages LPI property and pending tables, maps devices and events to physical LPIs, and implements GICv4/GICv4.1 virtual LPI, vPE doorbell, and vSGI support.

It is the main MSI and virtualization companion to `irq-gic-v3.c`. The GICv3 driver discovers LPI capability and calls this file to probe ITS nodes, create MSI domains, initialize per-CPU LPI state, and expose GICv4 support.

## Important APIs and Data Structures

`struct its_node` represents one ITS block. It owns the MMIO base, optional SGIR base, command queue, BASER tables, collections, fwnode, MSI base callback, hardware typer, saved suspend state, device list, quirk flags, NUMA node, MSI domain flags, and GICv4 state such as list number and VLPI redistributor offset.

`struct its_baser` caches each GITS_BASER table allocation, programmed value, page order, and ITS page size.

`struct its_collection` maps a collection ID to a target redistributor address or CPU-number encoding. One collection is maintained per CPU.

`struct event_lpi_map` records a device's allocated LPI bitmap, event-to-collection map, LPI base, VLPI lock, VM pointer, VLPI maps, and VLPI count.

`struct its_device` represents a DevID and its Interrupt Translation Table. It links into the owning ITS device list and carries shared-device state for aliased devices.

`struct its_cmd_desc` and `struct its_cmd_block` form the software and hardware representations of ITS commands. Builder functions encode MAPD, MAPC, MAPTI, MOVI, DISCARD, INV, INT, CLEAR, INVALL, VMAPP, VMAPTI, VMOVI, VMOVP, VINVALL, INVDB, and VSGI commands.

Public init/runtime entry points visible in this file include `its_init()`, `its_cpu_init()`, and `its_lpi_memreserve_init()`. It also supplies the VPE and SGI domain ops consumed by `irq-gic-v4.c` through `its_init_v4()`.

## Control Flow

Top-level initialization starts in `its_init(handle, rdists, parent_domain, irq_prio)`. It creates the ITT gen_pool, records the shared redistributor data, parent irqdomain, and LPI priority, probes ITS nodes from Device Tree or ACPI, allocates global LPI property and pending tables, detects GICv4/v4.1 support, initializes the VPE domain when possible, registers syscore suspend/resume hooks, and returns.

OF and ACPI probing follow the same two-phase pattern: reset all candidate ITS blocks first with `its_reset_one()`, then map and probe each node. `its_node_init()` maps registers, validates the ITS, initializes locks and lists, reads `GITS_TYPER`, and records the default MSI base callback. `its_probe_one()` applies quirks, handles GICv4 ITS list or GICv4.1 SGIR setup, allocates the command queue, allocates BASER tables, allocates collections, programs CBASER/CWRITER, enables the ITS, creates the MSI parent irqdomain, and links the node into `its_nodes`.

Command submission is serialized by the ITS lock. `its_send_single_command()` and `its_send_single_vcommand()` allocate a command queue entry, call a builder, flush or barrier the command memory, optionally add SYNC or VSYNC, post CWRITER, and wait until CREADR reaches the posted range.

LPI setup begins with `allocate_lpi_tables()`. It detects firmware-preallocated redistributor tables, initializes or reuses the global property table in `its_setup_lpi_prop_table()`, initializes the LPI range allocator, and preallocates per-CPU pending tables. `its_cpu_init()` later disables unsafe inherited LPIs when possible, programs each CPU redistributor's PROPBASE/PENDBASE, enables LPIs, initializes GICv4 VPE L1 tables when needed, and maps ITS collections for the current CPU.

Device MSI allocation uses `its_msi_prepare()` to resolve the DevID from MSI scratchpad data, find or create an `its_device`, and allocate its ITT and LPI range. `its_irq_domain_alloc()` reserves event IDs inside that LPI range, prepares the IOMMU MSI address, allocates parent GIC LPI irqs, and installs `its_irq_chip`. Activation selects a target CPU, updates the event collection map, and sends MAPTI.

Runtime LPI operations update the property table through `lpi_write_config()` and invalidate with DirectLPI, INV, or VINV depending on hardware and forwarding state. Affinity changes use MOVI to retarget the event to another collection.

GICv4 VLPI mapping enters through `its_irq_set_vcpu_affinity()`. MAP_VLPI allocates or reuses per-device VLPI maps, maps all required vPEs to the ITS, marks the irq forwarded, writes guest properties, discards the physical mapping, and sends VMAPTI. Unmap discards the virtual mapping, restores MAPTI to the physical LPI, resets properties, and potentially unmaps the VM from the ITS.

VPE doorbell domains are implemented by `its_vpe_domain_ops`. Allocation reserves doorbell LPIs, allocates a VM property table, initializes each vPE ID and pending table, allocates parent GIC LPIs, and installs either the GICv4.0 or GICv4.1 vPE irqchip. Activation maps vPEs eagerly when required. Affinity changes issue VMOVP and handle proxy doorbell relocation or GICv4.1 invalidation workarounds.

GICv4.1 virtual SGIs are implemented by `its_sgi_domain_ops` and `its_sgi_irq_chip`. They maintain per-vPE SGI config, send VSGI commands for enable/disable/priority/group/clear, can pend through GITS_SGIR, and read pending state through redistributor VSGI registers.

## Dependencies

This file depends on Linux MSI, irqdomain, IOMMU DMA MSI preparation, ACPI/IORT, OF/platform discovery, memory encryption helpers, genalloc, memblock/reserved memory, EFI persistent reservations, CPU hotplug, syscore suspend/resume, percpu state, and common GIC helpers.

It consumes `struct rdists` and the parent GIC domain from `irq-gic-v3.c`. It calls `its_init_v4()` from `irq-gic-v4.c` when GICv4 support is usable. It uses the MSI parent helper definitions from `irq-gic-its-msi-parent.h` and `irq-msi-lib`.

Firmware dependencies include Device Tree `arm,gic-v3-its` nodes with `msi-controller`, ACPI MADT generic translator entries, optional ACPI SRAT ITS affinity entries, IORT domain token registration, and optional quirk properties such as `dma-noncoherent` or Socionext pre-ITS data.

## Integration Points

The MSI irqdomain created by `its_init_domain()` is a parent MSI domain over the GIC root irqdomain. PCI and platform MSI layers allocate through it, while the parent GIC domain sees LPIs with hwirqs starting at 8192.

The redistributor state from `irq-gic-v3.c` determines LPI capability, DirectLPI availability, GICv4/v4.1 feature exposure, cacheability behavior, and per-CPU redistributor bases. Per-CPU `its_cpu_init()` is called from the GICv3 CPU startup path.

The GICv4 API in `irq-gic-v4.c` calls into this file indirectly through irqchip methods and VPE/SGI domain ops. That API maps KVM vPE/VLPI actions onto `irq_set_vcpu_affinity()`, `irq_set_irqchip_state()`, and irqdomain allocation.

Syscore suspend/resume hooks quiesce all ITS nodes, save CBASER/CTLR, restore command queues and BASER tables, re-enable the ITS, and reinitialize collections where needed.

## Risks

Command queue handling is timing-sensitive. Queue full and command completion waits are bounded to about one second; ITS lockups produce rate-limited errors, but failed command delivery can leave hardware and software mappings inconsistent.

Memory coherency is a major risk area. Command queues, BASER tables, ITTs, property tables, pending tables, VPE tables, and indirect L2 tables all require correct shareability/cacheability probing and explicit cache maintenance on non-coherent systems.

LPI allocation is global and range-based. Allocation prefers low-cost first-fit ranges, while free is more expensive and must correctly merge ranges. Device teardown depends on all event bitmap bits being released before the `its_device` can be destroyed.

Firmware or hardware handed-over LPI state can be unsafe. The code tries to detect reserved preallocated tables and taints the kernel when memory reservation assumptions are violated; failure to disable inherited LPIs can imply memory corruption.

GICv4 behavior is complex and highly stateful. vPE affinity changes affect all VLPIs targeting that vPE, so locks around `vpe->col_idx`, VM mapping state, and redistributor access are essential. GICv4.0 proxy-device behavior is especially fragile because fake device/event mappings are used to invalidate doorbell LPIs when DirectLPI is unavailable.

The code has many platform quirks that alter table sizing, cacheability, address windows, VLPI offsets, and allocation masks. Regression risk is high if generic cleanup changes the order of quirk application, BASER programming, or redistributor feature checks.

## Test and Build Signals

Build coverage depends on `CONFIG_ARM_GIC_V3_ITS` and optional ACPI, NUMA, EFI, IORT, memory encryption, GICv4, and platform errata configurations.

Boot-time signals include logs for ITS resources, allocated BASER tables, command queue cache flushing, LPI property table address, preallocated redistributor tables, per-CPU pending tables, ITS list numbers, GICv4.1 mode, DirectLPI use, proxy DevID allocation, and warnings when no ITS is available.

Functional validation should cover MSI/MSI-X allocation and teardown, interrupt delivery for multiple vectors, MSI address composition through IOMMU DMA, CPU affinity movement with MOVI, CPU hotplug LPI initialization, kexec/EFI memory reservation paths, suspend/resume of ITS state, non-coherent/cache-flushing systems, multiple ITS nodes with NUMA affinity, and GICv4/v4.1 KVM flows including vPE allocation, VLPI map/unmap, doorbell pending state, VMOVP migration, INVALL, and vSGI operations.
