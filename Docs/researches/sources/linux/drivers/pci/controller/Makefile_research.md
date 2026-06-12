# Research: sources/linux/drivers/pci/controller/Makefile

## Purpose
This Makefile maps PCI controller Kconfig symbols to controller driver objects and family subdirectories. It is the build dispatch layer for host-controller implementations under `drivers/pci/controller`.

## Important APIs and Data Structures
- `obj-$(CONFIG_PCIE_CADENCE) += cadence/` enters the Cadence family subdirectory.
- Direct object mappings cover Aardvark, Hyper-V, Marvell, Tegra, Renesas, generic host, Thunder ECAM/PEM, Xilinx, X-Gene, Versatile, iProc, Altera, Rockchip, MediaTek, VMD, Broadcom, Loongson, HiSilicon, Apple, MT7621, and Aspeed drivers.
- `obj-y += dwc/ mobiveil/ plda/` always descends into other controller-family subdirectories, letting their local Makefiles gate objects.
- ACPI/ARM64 quirk objects are conditionally added under nested `CONFIG_ACPI` and `CONFIG_PCI_QUIRKS`.

## Control Flow
Kbuild evaluates config symbols from `controller/Kconfig`, includes matching object files, and descends into selected or unconditional subdirectories. Some drivers share core objects on one line, such as R-Car host/endpoint pairs. ACPI MCFG quirk drivers are built on ARM64 when ACPI and PCI quirks are enabled even if their DT-facing Kconfig options are disabled.

## Dependencies
The file depends on Kconfig symbols defined in `controller/Kconfig` and sourced family Kconfigs. It relies on subdirectory Makefiles for Cadence, DesignWare, Mobiveil, and PLDA object selection.

## Integration Points
Built controller objects provide PCI host bridge drivers, ECAM quirks, MSI support, and platform/firmware integration used by the PCI core resource and enumeration paths. The Cadence line connects to `controller/cadence/Makefile`.

## Risks
Kconfig/Makefile drift is the main risk: a symbol without an object mapping silently produces a dead option, while a stale object mapping breaks builds. Shared object lines must match each driver's link expectations. Always-descended subdirectories must not compile unintended code without config gates.

## Test and Build Signals
Build validation should check each visible controller Kconfig symbol produces the expected object, allmodconfig does not duplicate object linkage, and ACPI+ARM64+PCI_QUIRKS builds include the intended quirk objects. `make W=1` and `COMPILE_TEST` configurations are useful for stale object detection.
