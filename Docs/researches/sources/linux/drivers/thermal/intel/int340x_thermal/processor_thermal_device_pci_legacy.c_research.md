# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_device_pci_legacy.c

## Purpose
This PCI driver supports older processor thermal devices. It primarily registers the shared ACPI processor thermal zone and optional legacy MMIO features, with special handling for Braswell auxiliary SoC DTS sensors.

## Important APIs/Data Structures
The driver allocates `struct proc_thermal_device`, calls `proc_thermal_add()` for ACPI/thermal-zone/sysfs setup, optionally stores `soc_dts`, and calls `proc_thermal_mmio_add()` with per-ID feature data. The Braswell MSI handler calls `intel_soc_dts_iosf_interrupt_handler()`.

## Control Flow
Probe enables the PCI device, allocates state, registers the common processor thermal interface, stores driver data, and for `PCI_DEVICE_ID_INTEL_BSW_THERMAL` initializes IOSF SoC DTS sensors with MSI interrupt support. It then adds MMIO features such as RAPL/FIVR/workload request depending on the ID table. Remove tears down SoC DTS/MSI if present, removes MMIO features, and removes the shared processor thermal interface.

## Dependencies
The file depends on PCI, ACPI-backed processor thermal helper code, optional MMIO helper code, and `intel_soc_dts_iosf` for BSW auxiliary sensors.

## Integration Points
The PCI ID table covers BDW, BSW, BXT, CNL, CFL, GLK, HSB, ICL, JSL, SKL, and TGL. It is the older counterpart to `processor_thermal_device_pci.c`.

## Risks
The BSW auxiliary DTS path treats missing aux sensors as non-fatal but logs an error. The empty `else` block after the BSW special case is harmless but suggests removed or placeholder logic. MSI setup is manually paired with `request_threaded_irq()` and `pci_disable_msi()`.

## Test/Build Signals
Build validates the older PCI ID set and shared helper linkage. Runtime signals include processor thermal zones on supported PCI IDs, optional RAPL/RFIM/workload sysfs on feature-enabled IDs, and `soc_dts` zones plus MSI interrupt handling on BSW.
