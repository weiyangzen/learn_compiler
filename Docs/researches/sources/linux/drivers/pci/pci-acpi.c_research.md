# Research: sources/linux/drivers/pci/pci-acpi.c

## Purpose

This file is the PCI core's ACPI integration layer. It handles ACPI PCI firmware policy, hotplug parameter programming, power and wake management, companion-device lookup, MSI-domain discovery, root bridge setup on generic ACPI ECAM platforms, and ACPI-driven PCI bus add/remove hooks.

## Important APIs/Data Structures

- `pci_acpi_dsm_guid` identifies the PCI Firmware Specification _DSM used for preserve-boot-config, reset delay, readiness durations, and device naming.
- `_HPX`/`_HPP` support is modeled by `struct hpx_type0`, `hpx_type1`, `hpx_type2`, and `hpx_type3`, with decode and programming helpers.
- Power APIs include `acpi_pci_choose_state()`, `acpi_pci_set_power_state()`, `acpi_pci_get_power_state()`, `acpi_pci_refresh_power_state()`, `acpi_pci_wakeup()`, and `acpi_pci_need_resume()`.
- Device association APIs include `pci_set_acpi_fwnode()`, `pci_acpi_set_companion_lookup_hook()`, `pci_acpi_clear_companion_lookup_hook()`, and the internal `acpi_pci_find_companion()`.
- Lifecycle hooks include `pci_acpi_setup()`, `pci_acpi_cleanup()`, `acpi_pci_add_bus()`, and `acpi_pci_remove_bus()`.
- MSI/root bridge APIs include `pci_msi_register_fwnode_provider()`, `pci_host_bridge_acpi_msi_domain()`, `pci_acpi_scan_root()`, and ACPI ECAM setup helpers.

## Control Flow

Early init reads ACPI FADT boot flags to disable MSI or ASPM when firmware says they are unsupported, then initializes ACPI PCI slots and ACPI PCI hotplug. Host bridge setup can preserve firmware BAR/window assignments based on the PCI _DSM, map MCFG/ECAM config space, create the root bus, claim preserved resources, assign unassigned resources, and configure subordinate PCIe settings.

For device setup, ACPI companion lookup first allows a registered special hook, then matches `_ADR` from PCI slot/function under the parent ACPI companion while filtering root-bus non-PCI ACPI objects. `pci_acpi_setup()` optimizes D3 delays from DSM data, marks external-facing root ports, registers EDR and PM notifiers, enables wake capability when applicable, and adds ACPI power dependencies. Cleanup removes those registrations and wake/dependency state.

Power control converts between PCI D-states and ACPI power states, blocks D3cold when PM QoS forbids power-off, invokes ACPI `_REG` notifications around config-space availability, and propagates wake enablement up to wake-capable bridges or root buses. Wake notifiers translate ACPI wake events into PCI PME handling and runtime resume requests.

Hotplug parameter programming walks up from a device to a bridge/root ACPI handle, prefers `_HPX`, falls back to `_HPP`, validates record formats, and programs selected PCI, PCI-X, PCIe AER, or Type 3 config registers according to firmware records.

## Dependencies

The file depends on ACPI core APIs, ACPI PCI root/hotplug/slot helpers, PCI ECAM/MCFG support, PCI PM core, PCIe port and AER definitions, IRQ domains, MSI fwnodes, IOMMU reset preparation, PM runtime/QoS, and internal PCI helpers from `pci.h`.

## Integration Points

PCI enumeration uses this file to attach ACPI companions, prepare root bridges, allocate ACPI IRQs on arm64/RISC-V, and notify ACPI hotplug/slot code about bus creation and removal. PCI PM calls into ACPI state, wake, bridge-D3, and reset helpers. MSI setup can discover ACPI-backed host bridge MSI domains through a fwnode provider registered by an irqchip driver.

## Risks

Firmware methods are optional and frequently inconsistent, so all DSM, HPP, HPX, and companion paths must validate object types and tolerate absence. Power-state transitions are sensitive to D3cold config-space loss, wake dependencies, bridge hotplug requirements, and firmware sleep-state expectations. Type 3 HPX programming writes arbitrary matched config registers; validation bugs could modify unsupported or unintended registers.

## Test/Build Signals

- Build signal: ACPI, PCI hotplug, ECAM, arm64/RISC-V, and IRQ-domain options exercise different sections.
- Boot signal: FADT `NO_MSI` and `NO_ASPM` messages disable the corresponding PCI features.
- Resource signal: ACPI root bridges map ECAM, scan root buses, and preserve or assign resources according to firmware policy.
- PM signal: suspend/resume and runtime PM maintain correct ACPI/PCI D-state and wake behavior, especially for D3cold and hotplug bridges.
- Firmware signal: `_HPX`/`_HPP`, `_RST`, DSM delay, DSM preserve-config, and MSI fwnode paths either apply successfully or fail without breaking enumeration.
