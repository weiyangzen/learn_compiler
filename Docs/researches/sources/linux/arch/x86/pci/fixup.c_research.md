# Research: sources/linux/arch/x86/pci/fixup.c

## Purpose
`fixup.c` collects x86-specific PCI quirks that repair chipset bugs, firmware mistakes, broken resource descriptions, suspend/resume regressions, and platform-specific power-management hazards.

## Important APIs/data structures
- A large set of `DECLARE_PCI_FIXUP_*` registrations spanning early/header/final/suspend/resume phases.
- Representative fixups include bridge rescans (`pci_fixup_i450nx`), BAR/resource flag repairs, ASPM filtering (`pcie_rootport_aspm_quirk`), immovable resource marking, DMA/address-window repairs, and D3/PME policy overrides.
- Shared globals like `quirk_aspm_offset[]` and saved ChromeOS capability headers support multi-stage quirks.

## Control flow
There is no single entrypoint; the PCI core invokes registered fixups at different lifecycle points. Early fixups alter enumeration-time behavior, header/final fixups adjust discovered resources and device policy, and suspend/resume fixups reapply or mask power-management state around sleep transitions.

## Dependencies
The file depends on PCI core quirk infrastructure, DMI matching, power-management helpers, AMD SMN/node helpers, HPET state, VGA arbitration, and generic PCIe capability accessors.

## Integration points
This file is deeply integrated with the generic PCI core’s quirk registration system. Its outputs influence bus scanning, BAR sizing, AER interpretation, DMA reachability, root-port power policy, and device-specific suspend/resume behavior.

## Risks
The breadth of hardware-specific behavior is the main maintenance risk. Many quirks assume exact vendor/device/DMI matches; overbroad matches can damage unrelated systems, while underbroad matches leave hard firmware bugs exposed.

## Test/build signals
Build signals are the many `DECLARE_PCI_FIXUP_*` macros. Runtime clues are device-specific info/warn logs such as disabled ASPM writes, restored capability headers, root-window insertion, or D3cold suppression.
