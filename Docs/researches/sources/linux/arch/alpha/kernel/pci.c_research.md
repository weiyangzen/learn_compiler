# Research: sources/linux/arch/alpha/kernel/pci.c

## Purpose
This file provides Alpha-generic PCI host-bridge management, resource alignment, PCI bus scanning, SRM configuration save/restore, console-resource claiming, and the `pciconfig_iobase` syscall. It is the central architecture PCI glue above per-chipset hose creation.

## Important APIs/Data Structures
- Global hose list `hose_head` / `hose_tail` and `pci_isa_hose`.
- Quirk handlers `quirk_isa_bridge()` and `quirk_cypress()`, plus `pcibios_fixup_final()`.
- `pcibios_align_resource()`: Alpha-specific resource placement policy for sparse/dense address spaces.
- `common_init_pci()`: main host-bridge scan and registration path.
- Allocation helpers `alloc_pci_controller()` and `alloc_resource()`.
- `pciconfig_iobase` syscall and `pci_iounmap()`.
- Optional SRM-save structures/functions under `ALPHA_RESTORE_SRM_SETUP`.

## Control Flow
`pcibios_init()` runs at `subsys_initcall` time and invokes the machine vector’s `init_pci`, which is expected to populate the hose list through chipset-specific code. `common_init_pci()` then walks that hose list, trims each hose’s MEM window to avoid DMA windows, creates a `pci_host_bridge`, scans the root bus, records bus-number ranges, and finally claims console resources, assigns unassigned resources, and adds discovered devices. Resource alignment enforces Alpha-specific IO minima and sparse-memory constraints. If SRM save/restore is enabled and the system is not probe-only, `pcibios_fixup_bus()` saves firmware device state for later `pci_restore_srm_config()`.

## Dependencies
- Generic PCI core and host-bridge APIs from `<linux/pci.h>`.
- Memblock allocators from `<linux/memblock.h>`.
- Alpha machine vector and hose helpers from `<asm/machvec.h>`, `"proto.h"`, and `"pci_impl.h"`.

## Integration Points
- Consumes hose objects created by chipset files like `core_tsunami.c` and `core_wildfire.c`.
- Supplies the architecture half of PCI enumeration used by the generic PCI subsystem.
- Exposes `isa_bridge` and `pci_iounmap` to other kernel code/modules.
- `pciconfig_iobase` is a userspace-visible Alpha syscall exposing hose address-space bases.

## Risks
- Resource alignment logic is highly Alpha-specific and encodes sparse-memory alias avoidance rules that are easy to regress.
- `common_init_pci()` relies on correct hose DMA-window metadata to trim allocatable MEM space; mistakes can overlap device BARs with DMA translation regions.
- SRM configuration save/restore is conditional and only covers devices seen during enumeration.
- `pciconfig_iobase` assumes domain 0 for bus/devfn lookups outside the direct hose case.

## Test/Build Signals
- Build signals: exports `pci_iounmap`, `isa_bridge`, and a large number of architecture PCI callbacks; integrates with `subsys_initcall`.
- Runtime signals: logs for SRM save/restore enablement and latency-timer fixups; correct bus scan and device enumeration are the main validation.
- No local tests exist; confidence comes from successful PCI discovery, resource assignment, and reboot/firmware handoff on Alpha systems.
