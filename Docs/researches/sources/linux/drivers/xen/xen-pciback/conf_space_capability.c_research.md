# Research: sources/linux/drivers/xen/xen-pciback/conf_space_capability.c

## Purpose
This file registers virtual config-space handlers for selected PCI capabilities exposed through Xen pciback: PM, VPD, MSI, and MSI-X.

## Important APIs and Data Structures
`struct xen_pcibk_config_capability` maps a capability ID to an array of `struct config_field` overlays. `xen_pcibk_config_capability_init()` registers the supported capability handlers. `xen_pcibk_config_capability_add_fields()` scans a device for each capability and adds a read-only capability-list header plus capability-specific fields.

## Control Flow
Initialization appends VPD, PM, MSI, and MSI-X descriptors to the global capability list. Per-device setup finds each capability offset with `pci_find_capability()`, then registers fields relative to that offset. VPD writes to the address field are denied when they request write access. PM initialization disables PME, PM reads mask shared PME capability bits, and PM control writes allow only selected bits while delegating power-state changes to PCI core. MSI/MSI-X flag writes are denied unless interrupt control is allowed, only approved bits change, and no incompatible interrupt type is already enabled.

## Dependencies
The file depends on Linux PCI capability constants and helpers, pciback device policy fields, and config-space registration/raw access functions from `conf_space.h`.

## Integration Points
`conf_space.c` calls capability init globally and adds fields during per-device virtual config initialization. Guest config accesses to PM/VPD/MSI/MSI-X registers are routed through these handlers after registration.

## Risks
Capability-relative offsets must be correct for all devices. Permissive mode bypasses MSI/MSI-X policy and writes raw values. Interrupt exclusivity depends on raw config reads from `xen_pcibk_get_interrupt_type()`. PM control writes must avoid enabling shared PME while still allowing legitimate power-state transitions. VPD write denial can affect guests expecting to update VPD.

## Test and Build Signals
Build requires PCI capability support and pciback config helpers. Runtime signals include read-only capability headers, disabled PME after initialization, controlled PM state changes, denied VPD writes with `PCI_VPD_ADDR_F`, and MSI/MSI-X enable policy matching `allow_interrupt_control` and current interrupt type.
