# Research: sources/linux/arch/x86/kernel/mmconf-fam10h_64.c

## Purpose
This file contains AMD Family 10h-specific logic to discover or enable PCI MMCONFIG on systems where firmware leaves it disabled or misconfigured. It computes a safe high-memory MMCONFIG base and programs the corresponding MSR when allowed.

## Important APIs/data structures
- `struct pci_hostbridge_probe pci_probes[]`: candidate host bridge locations used to detect supported AMD hardware.
- `fam10h_pci_mmconf_base`: chosen MMCONFIG base cached globally.
- `get_fam10h_pci_mmconf_base()`: scans hardware state and high-MMIO ranges to pick a valid base.
- `fam10h_check_enable_mmcfg()`: validates current MMCONFIG MSR state and enables/programs it if necessary.
- DMI integration:
  - `set_check_enable_amd_mmconf()`
  - `check_enable_amd_mmconf_dmi()`

## Control flow
When DMI or PCI probe flags request it, `fam10h_check_enable_mmcfg()` reads `MSR_FAM10H_MMIO_CONF_BASE` and determines whether a trustworthy MMCONFIG window is already enabled. If not, it calls `get_fam10h_pci_mmconf_base()`, which verifies a supported AMD host bridge, reads `SYSCFG` and `TOP_MEM2`, collects high-MMIO windows from PCI config space, sorts them, and searches for a valid 256-bus MMCONFIG aperture that avoids reserved HT space. If a base is found, the function updates the MMCONFIG MSR with the base, bus-range bits, and enable bit.

## Dependencies
- Early PCI config-space access and AMD-specific MSRs.
- DMI matching for platforms that require this workaround.
- ACPI/PCI probing state via `pci_probe` and `acpi_pci_disabled`.
- Range sorting utilities and MMCONFIG constants from x86 PCI headers.

## Integration points
- Used during early x86 PCI/MMCONFIG initialization on affected AMD systems.
- DMI hook `check_enable_amd_mmconf_dmi()` selectively enables the workaround on matching machines such as Sun systems.

## Risks
- The code relies on hardware-specific assumptions about MMIO windows and reserved address space; miscalculations could overlap other MMIO regions.
- If no safe base is found, it clears the check-enable flag and silently leaves MMCONFIG disabled.
- APs are expected to match the BSP’s setting; inconsistency here would be problematic.

## Test/build signals
- Boot logs should show `Enable MMCONFIG on AMD Family 10h` when the workaround activates.
- DMI-matched systems and early PCI access are prerequisites for exercising the path.
- Correct PCI extended config access above bus 0/segment 0 is the practical runtime signal.
