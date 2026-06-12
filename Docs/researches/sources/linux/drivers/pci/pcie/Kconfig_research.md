# Research: sources/linux/drivers/pci/pcie/Kconfig

## Purpose

`Kconfig` defines the build-time feature switches for PCI Express port bus support and the services hosted on that bus. It controls whether native PCIe hotplug, AER, AER injection, ECRC policy, ASPM, PME, DPC, PTM, and EDR support are compiled and exposed.

## Important APIs/Data Structures

The file does not define C APIs or data structures. Its important symbols are configuration interfaces:

- `PCIEPORTBUS` enables the PCI Express Port Bus.
- `HOTPLUG_PCI_PCIE` enables native PCIe hotplug when hotplug and the port bus are available.
- `PCIEAER` enables Advanced Error Reporting and selects `RAS`.
- `PCIEAER_INJECT` enables software AER injection and selects `GENERIC_IRQ_INJECTION`.
- `PCIE_ECRC` enables ECRC policy control.
- `PCIEASPM` and its policy choice select OS control of ASPM and the default policy.
- `PCIE_PME` is an internal default-enabled option when `PCIEPORTBUS && PM`.
- `PCIE_DPC` enables Downstream Port Containment and depends on AER.
- `PCIE_PTM` enables Precision Time Measurement.
- `PCIE_EDR` enables ACPI Error Disconnect Recover and depends on DPC plus ACPI.

## Control Flow

The configuration flow is dependency-driven. `PCIEPORTBUS` is the root switch for most port services. Hotplug, AER, PME, DPC, and EDR are gated behind it directly or indirectly. DPC depends on both the port bus and AER, while EDR depends on DPC and ACPI. ASPM is independently default-enabled, with a policy choice deciding whether initial behavior follows firmware, performance, powersave, or powersupersave.

## Dependencies

Dependencies include generic PCI hotplug, PM, ACPI, RAS, generic IRQ injection, and expert configuration visibility. USB4 influences defaults for `PCIEPORTBUS` and native hotplug because Thunderbolt/USB4 PCIe tunneling expects these facilities.

## Integration Points

The symbols map directly to objects in the companion `Makefile`: `PCIEPORTBUS` builds the port driver and bandwidth controller, `PCIEAER` builds AER and recovery, `CONFIG_CXL_RAS` separately controls CXL RCH AER support, `PCIEAER_INJECT` builds the injector, `PCIE_PME` builds PME, `PCIE_DPC` builds DPC, `PCIE_PTM` builds PTM, and `PCIE_EDR` builds EDR.

## Risks

The main risk is dependency drift between Kconfig and service code. For example, DPC assumes AER support, EDR assumes ACPI notification infrastructure and DPC recovery, and AER injection assumes the AER service and IRQ injection support. Defaults also matter: enabling ASPM by default changes power behavior, while USB4-driven defaults can enable native hotplug/port services on systems that rely on tunneling.

## Test/Build Signals

Build signals are configuration coverage across enabled and disabled combinations. Important combinations include `PCIEPORTBUS=n`, `PCIEAER=y/n`, `PCIE_DPC=y` with `PCIE_EDR=y`, `PCIEASPM` policy variants, and `PCIEAER_INJECT=m`. Runtime signals include visible port service devices, `/sys/module/pcie_aspm/parameters/policy`, native PME operation under PM, DPC service probing, and ACPI EDR notifier installation when configured.
