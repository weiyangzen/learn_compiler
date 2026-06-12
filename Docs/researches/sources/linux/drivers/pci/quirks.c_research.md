# Research: sources/linux/drivers/pci/quirks.c

## Purpose

`quirks.c` is the central PCI core catalog for hardware-specific workarounds that are not naturally owned by an individual device driver or by architecture code. It provides the generic fixup dispatcher used by PCI enumeration, suspend/resume, enable, and final initialization passes, then registers hundreds of vendor/device/class fixups with `DECLARE_PCI_FIXUP_*` macros.

The file also exposes shared PCI core helpers for failed PCIe link retraining, device-specific reset selection, ACS emulation/enabling quirks, and selected capability corrections. Its scope is intentionally broad: resource sizing defects, class-code fixes, power-management defects, interrupt/MSI restrictions, reset hazards, DMA aliasing, ACS/IOMMU isolation, ATS/FLR disablement, and PCIe feature errata.

## Important APIs/Data Structures

- `pcie_failed_link_retrain(struct pci_dev *dev)`: exported PCIe workaround for downstream ports whose link fails to reach DLL active state after bandwidth-management events. It can force 2.5 GT/s retraining, then restore a higher target speed for known-safe ASMedia ASM2824 ports.
- `pci_fixup_device(enum pci_fixup_pass pass, struct pci_dev *dev)`: exported dispatcher that selects the linker-defined fixup section for the requested pass and calls matching hooks.
- `pci_apply_final_quirks()`: `fs_initcall_sync()` pass that enables final quirks and applies them to all already-enumerated devices. It also derives `pci_cache_line_size`.
- `pci_dev_specific_reset(struct pci_dev *dev, bool probe)`: table-driven entry point for device-specific reset methods when generic FLR/PM reset is not enough or not advertised.
- `pci_dev_specific_acs_enabled(struct pci_dev *dev, u16 acs_flags)`: table-driven ACS capability emulation for devices that do not expose standard ACS but have equivalent isolation semantics.
- `pci_dev_specific_enable_acs(struct pci_dev *dev)` and `pci_dev_specific_disable_acs_redir(struct pci_dev *dev)`: device-specific ACS programming hooks, primarily for Intel PCH root ports.
- `pci_disable_broken_acs_cap(struct pci_dev *pdev)`: clears broken ACS Source Validation reporting on affected IDT switches.
- Fixup sections: `__start_pci_fixups_early`, `header`, `final`, `enable`, `resume`, `resume_early`, `suspend`, and `suspend_late` provide linker-populated arrays of `struct pci_fixup`.
- Tables include `pci_dev_reset_methods[]`, `pci_dev_acs_enabled[]`, `pci_dev_acs_ops[]`, large vendor/device ID lists, and many one-off static helper functions.
- Device state mutated by quirks includes `struct pci_dev` fields such as `class`, `dev_flags`, `no_msi`, `no_64bit_msi`, `pme_support`, `d3hot_delay`, `d3cold_delay`, `ats_cap`, `acs_capabilities`, `mmio_always_on`, `rom_bar_overlap`, `multifunction`, `broken_intx_masking`, `clear_retrain_link`, and resource descriptors.

## Control Flow

The generic fixup path starts when the PCI core calls `pci_fixup_device()` with a pass. The function selects the matching section bounds, skips final quirks until `pci_apply_final_quirks()` flips `pci_apply_fixup_final_quirks`, and delegates to `pci_do_fixups()`. `pci_do_fixups()` linearly scans fixup entries, matching class with `class_shift`, vendor, and device against `struct pci_dev`; matching hooks are invoked with timing diagnostics from `fixup_debug_start()` and `fixup_debug_report()`.

Final quirks run later through `pci_apply_final_quirks()`, which iterates `for_each_pci_dev()`, calls `pci_fixup_device(pci_fixup_final, dev)`, and computes a global cache-line-size default from device config space if the architecture did not set one.

The remainder of the file is a set of registered hooks. Early/header hooks typically correct config-space interpretation before drivers bind: class-code changes, BAR/resource shape changes, hidden SMBus/ACPI resource discovery, broken capability chains, FLR/ATS/MSI restrictions, and bridge flags. Final/enable/resume hooks commonly program registers or update runtime policy after enumeration is stable. Suspend hooks handle late platform-specific power sequencing such as Apple Thunderbolt poweroff.

Device-specific reset control is separate from the fixup sections. `pci_dev_specific_reset()` scans `pci_dev_reset_methods[]` by vendor/device, wraps the chosen method with `pci_dev_reset_iommu_prepare()` and `pci_dev_reset_iommu_done()`, and returns `-ENOTTY` when no method applies. Individual reset methods may call `pcie_flr()`, map BARs with `pci_iomap()`, quiesce NVMe controllers, or delay after FLR.

ACS control is also table-driven. `pci_dev_specific_acs_enabled()` scans `pci_dev_acs_enabled[]` and asks candidate callbacks whether the requested ACS flags are provided by hardware or equivalent topology constraints. Enabling/disabling ACS uses `pci_dev_acs_ops[]`, which programs Intel-specific RCBA/MPC or SPT ACS control registers where applicable.

## Dependencies

The file depends heavily on PCI core internals from `pci.h` and public PCI APIs from `<linux/pci.h>`, including config-space accessors, capability helpers, resource APIs, reset helpers, ASPM/PCIe helpers, DMA alias APIs, and fixup registration macros. Additional dependencies include AER, ACPI/DMI, IOMMU reset coordination, runtime PM, delay/time APIs, NVMe register definitions, Switchtec NTB register layouts, platform Apple helpers, and optional architecture IO-APIC support.

Build-time feature gates affect visible behavior: `CONFIG_HAVE_ARCH_PREL32_RELOCATIONS`, `CONFIG_X86_IO_APIC`, `CONFIG_ARM64 && CONFIG_PCI_ATS`, `CONFIG_PCI_MSI`, `CONFIG_PCI_ATS`, `CONFIG_PCIEASPM`, `CONFIG_PCIE_DPC`, `CONFIG_PCIEAER`, ACPI, and suspend support conditionally include or alter quirks.

## Integration Points

This file integrates with PCI enumeration through the fixup section mechanism used by `DECLARE_PCI_FIXUP_*`. It affects driver binding by changing class codes, enabling hidden functions, adding device links, disabling MSI/ATS/FLR, altering power-management capabilities, and marking resources for reassignment. It integrates with IOMMU grouping through DMA aliases and ACS emulation/enabling, with reset flows through `pci_dev_specific_reset()`, with link management through `pcie_failed_link_retrain()`, and with platform firmware through ACPI and DMI checks.

The final fixup initcall means some behavior only appears after the PCI core has a global view of devices. Runtime paths also revisit quirks on enable and resume, which is important for register programming that firmware or reset may undo.

## Risks

The main risk is over-broad matching: a vendor/device/class rule that hits an unintended revision can disable capabilities, change resources, or program registers incorrectly. Many quirks encode undocumented or vendor-specific register offsets, so small mistakes can cause boot, suspend/resume, interrupt, DMA isolation, or reset regressions.

Ordering matters. Early/header hooks may affect later capability discovery and driver matching, while final hooks are delayed by `pci_apply_fixup_final_quirks`. Some hooks iterate global device lists or subordinate buses and must tolerate hotplug. Device-specific reset methods can touch live MMIO and must avoid leaving devices or IOMMU state inconsistent. ACS emulation can weaken or incorrectly assert isolation, directly affecting VFIO/IOMMU grouping and peer-to-peer DMA safety.

Conditional compilation is another risk: behavior can differ substantially between configs, especially with ATS, MSI, AER, ASPM, ACPI, and architecture-specific IO-APIC support.

## Test/Build Signals

Compile-time signals include successful builds across configurations that enable PCI, MSI, ATS, ASPM, AER, DPC, ACPI, suspend, Switchtec, and relevant architecture options. Warning-free builds matter because many entries are static and config-gated.

Runtime signals are mostly hardware-specific: `pci_info()`, `pci_warn()`, and `pci_err()` messages showing fixup invocation, slow fixup timings, link retraining, disabled features, ACS workarounds, reset timeouts, resource changes, and power-management changes. Functional validation requires enumeration on affected hardware, suspend/resume, hotplug, driver binding, VFIO/IOMMU grouping, MSI delivery, reset paths, and PCIe link stability. For generic paths, useful tests include booting with `initcall_debug`, checking `lspci -vv` capability/resource results, verifying IOMMU groups and DMA aliases, and exercising device reset/probe cycles.
