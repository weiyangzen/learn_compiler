# Research: sources/linux/drivers/platform/x86/pmc_atom.c

## Purpose
`pmc_atom.c` initializes and exposes Intel Bay Trail/Cherry Trail Atom SoC Power Management Controller registers. It provides low-level PMC register reads, debugfs state reporting, platform clock registration, a power-off path, and s2idle diagnostics.

## Important APIs/Data Structures
`struct pmc_dev` holds the global mapped PMC base, register map, debugfs root, and init flag. `struct pmc_reg_map` and `struct pmc_bit_map` describe D3, function-disable, and power-island status bits for Bay Trail and Cherry Trail. The exported API is `pmc_atom_read(int offset, u32 *value)`. `struct pmc_data` binds register maps with platform clock descriptions.

## Control Flow
`device_initcall(pmc_atom_init)` scans all PCI devices for Intel PMC IDs rather than binding as a PCI driver, because another driver owns the multifunction device. `pmc_setup_dev()` reads ACPI and PMC base addresses, installs `pm_power_off` when possible, maps PMC MMIO, programs wake-enable policy, creates debugfs files, registers `clk-pmc-atom`, registers s2idle checks, and marks the global device initialized.

## Dependencies
The driver depends on PCI config access, ACPI, IO mapping, debugfs/seq_file when enabled, platform clock data, suspend/LPS0 hooks, DMI, and SIMATIC IPC DMI helper data for a clock-critical quirk.

## Integration Points
Debugfs files under `pmc_atom` expose device D-state, power-island, and sleep-residency information. `clk-pmc-atom` consumes the mapped register base and clock table. The s2idle hook reports devices or forced-on PMC clocks that may block low-power idle.

## Risks
Global singleton state assumes only one PMC. Register definitions are SoC-specific, so wrong PCI IDs or maps can misreport state. Some D0 status bits are known false positives and are filtered only by static masks. `pm_power_off` assignment depends on ACPI base availability and no preexisting power-off handler.

## Test/Build Signals
Build coverage is tied to x86 platform, PCI, ACPI, and optional DEBUG_FS/SUSPEND. Runtime evidence includes `pmc_atom` debugfs files, platform clock registration, and s2idle diagnostic messages on Bay Trail or Cherry Trail hardware.
