# Research: sources/linux/drivers/pci/controller/vmd.c

## Purpose
This file implements the Intel Volume Management Device driver. A VMD device exposes a PCIe hierarchy behind its own config and memory BARs, so the driver creates an emulated PCI root domain, maps VMD config space, manages resource windows, and either remaps or forwards child-device MSI/MSI-X interrupts.

## Important APIs/data structures
- `enum vmd_features` describes per-device capabilities such as membar shadow registers, bus restrictions, MSI remap bypass, first-vector offset, and BIOS power-management quirks.
- `struct vmd_dev` stores the parent PCI device, cfgbar mapping, IRQ domain, resource windows, emulated domain data, and root bus.
- `struct vmd_irq` and `struct vmd_irq_list` map child MSI/MSI-X requests onto shared VMD vectors with SRCU-protected dispatch.
- `vmd_ops` implements serialized config-space reads/writes through the VMD cfgbar.
- `vmd_ids[]` maps Intel device IDs to feature flags.

## Control flow
`vmd_probe()` validates CFGBAR size, allocates state and an instance ID, enables the PCI device with managed PCI helpers, maps CFGBAR, sets DMA mask, and calls `vmd_enable_domain()`. Domain enablement computes bus and memory resources, optionally reads physical membar offsets, configures MSI remapping or bypass, creates a root bus with `vmd_ops`, attaches resource windows, scans the child bus, resets downstream bridges, assigns resources, applies power-management quirks, configures PCIe settings under real root ports, and adds devices. Interrupts enter `vmd_irq()`, which walks enabled child IRQs on the VMD vector and calls `generic_handle_irq()`.

## Dependencies
- Uses PCI core, PCI ECAM offset macros, MSI parent-domain helpers, IRQ domains, SRCU, ACPI companion lookup hooks, and Xen detection.
- Relies on VMD BAR layout: CFGBAR 0, MEMBAR1 2, MEMBAR2 4.
- Uses x86 MSI message layout fields and architecture IRQ-domain support.
- Depends on managed PCI resources from `devres.c` through `pcim_enable_device()` and `pcim_iomap()`.

## Integration points
- Registers as PCI driver `vmd` for Intel VMD device IDs.
- Creates emulated PCI domains starting at 0x10000 and links the VMD device sysfs node to the domain bus.
- Installs a temporary ACPI companion lookup hook while scanning the virtual domain.
- Copies host bridge native-control flags from the physical root bridge to the VMD bridge.

## Risks
- Config-space access is serialized because some hardware can deadlock; any bypass of `vmd_ops` would be unsafe.
- MSI remap bypass is disabled under Xen and when physical offset translation is required; feature flag mistakes can break interrupts.
- Resource offsets from shadow registers or vendor-specific capabilities are required for some virtualization cases.
- IRQ sharing/count tracking is protected by a global raw spinlock and SRCU; missed disable/free synchronization can dispatch stale child IRQs.

## Test/build signals
- Build coverage requires `CONFIG_VMD` with PCI MSI support and optional ACPI/PM paths.
- Runtime signals include `Bound to PCI domain ...`, child NVMe/root-port enumeration behind VMD, working MSI/MSI-X interrupts, and sysfs `domain` link creation.
- Suspend/resume should free and re-request VMD IRQs and restore MSI remapping state.
