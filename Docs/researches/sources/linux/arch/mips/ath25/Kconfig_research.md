# Research: sources/linux/arch/mips/ath25/Kconfig

## Purpose
This Kconfig fragment defines the selectable ath25 SoC families and optional AR2315 PCI controller support.

## Important APIs/Data Structures
- `SOC_AR5312` and `SOC_AR2315` enable the legacy and newer ath25 SoC subfamilies.
- `PCI_AR2315` selects the AR2315 PCI controller path and pulls in supporting architecture symbols such as `ARCH_HAS_PHYS_TO_DMA` and `FORCE_PCI`.

## Control Flow
There is no runtime flow. During configuration, selecting `ATH25` enables one or both SoC subfamilies, and `PCI_AR2315` becomes available only when `SOC_AR2315` is enabled.

## Dependencies
- Depends on the parent `ATH25` architecture option.
- `PCI_AR2315` depends on `SOC_AR2315`.

## Integration Points
The symbols here control which source files from `arch/mips/ath25` are compiled and whether AR2315 PCI initialization code is reachable.

## Risks
- Enabling unnecessary SoC families increases image size, but the defaults intentionally enable both subfamilies for broad coverage.
- `PCI_AR2315` has architecture-wide side effects through selected symbols.

## Test/Build Signals
- `make menuconfig` visibility and symbol propagation are the main checks.
- Successful conditional compilation of `ar5312.o`, `ar2315.o`, and PCI code reflects correct Kconfig wiring.
