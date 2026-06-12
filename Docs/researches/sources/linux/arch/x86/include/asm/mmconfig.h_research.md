# Research: sources/linux/arch/x86/include/asm/mmconfig.h

## Purpose
Declares the x86 helpers that enable or validate PCI MMCONFIG/ECAM support on AMD systems with known quirks.

## Important APIs/Data Structures
- `fam10h_check_enable_mmcfg()` and `check_enable_amd_mmconf_dmi()` are the only exported hooks.

## Control Flow
- When `CONFIG_PCI_MMCONFIG` is disabled both hooks become empty inline stubs.

## Dependencies
- The contract depends on PCI MMCONFIG support being configured into the kernel.

## Integration Points
- Called by early PCI initialization on AMD hardware to decide whether memory-mapped config space can be enabled safely.

## Risks
- This file sits at the intersection of firmware quirks and PCI enumeration. Wrong decisions here can make ECAM unusable or unsafe on specific platforms.

## Test/Build Signals
- The build signal is `CONFIG_PCI_MMCONFIG`.
- Validation comes from successful PCI enumeration on affected AMD platforms and from DMI/family-specific quirk coverage.
