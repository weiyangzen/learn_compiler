# Research: sources/linux/drivers/pci/pci-mid.c

## Purpose

This file enables Intel MID platform-specific PCI power management hooks. It detects supported Intel Atom MID CPU families and forwards PCI power-state operations to Intel MID platform code.

## Important APIs/Data Structures

- `pci_use_mid_pm()` reports whether MID PCI PM is active.
- `mid_pci_set_power_state()` forwards state changes to `intel_mid_pci_set_power_state()`.
- `mid_pci_get_power_state()` forwards state reads to `intel_mid_pci_get_power_state()`.
- `lpss_cpu_ids` lists supported Saltwell and Silvermont MID CPU families.
- `pci_mid_pm_enabled` is the detected runtime flag.

## Control Flow

`mid_pci_init()` runs as an `arch_initcall()`, matches the boot CPU against `lpss_cpu_ids`, and enables the MID PM flag on matching platforms. Later PCI power-management code can test `pci_use_mid_pm()` and call the MID wrappers.

## Dependencies

The file depends on x86 CPU matching, Intel family identifiers, Intel MID platform PM functions, and the PCI core internal header.

## Integration Points

PCI power-management paths use these helpers when platform policy selects Intel MID PM instead of generic ACPI or native PCI PM. The CPU ID table must stay synchronized with the x86 Intel MID power code.

## Risks

Incorrect CPU matching can enable platform-specific PM on unsupported machines or miss required MID handling on supported ones. The wrappers assume Intel MID platform functions implement the full state transition semantics expected by PCI PM.

## Test/Build Signals

- Build signal: x86 Intel MID configuration provides required platform headers/functions.
- Boot signal: matching MID systems set `pci_mid_pm_enabled`.
- Runtime signal: PCI power-state get/set calls route through Intel MID helpers when enabled.
