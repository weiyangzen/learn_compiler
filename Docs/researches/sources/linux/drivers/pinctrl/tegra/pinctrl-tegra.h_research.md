# Research: sources/linux/drivers/pinctrl/tegra/pinctrl-tegra.h

## Purpose
This header defines the shared data model for Tegra pinctrl drivers. It is the contract between SoC-specific pin table files and the common implementation in `pinctrl-tegra.c`.

## Important APIs/Data Structures
`struct tegra_pmx` is the runtime driver state: device, pinctrl device, SoC data pointer, generated function metadata, group pin scratch storage, GPIO range, pinctrl descriptor, MMIO banks, suspend backup buffer, and per-group GPIO/SFIO configuration.

`enum tegra_pinconf_param`, `enum tegra_pinconf_pull`, and `enum tegra_pinconf_tristate` define Tegra-specific packed pinconf parameters. `TEGRA_PINCONF_PACK()`, `TEGRA_PINCONF_UNPACK_PARAM()`, and `TEGRA_PINCONF_UNPACK_ARG()` encode/decode those values.

`struct tegra_function` stores generated function-to-group mappings. `struct tegra_pingroup` describes one SoC group, including pin list, four mux function choices, mux/pull/tristate/drive registers, bank IDs, bit positions, field widths, optional SFIO selection, and parked-bit masks.

`struct tegra_pinctrl_soc_data` is the static SoC table passed into the common probe routine. It declares GPIO count/compatible, pin descriptors, function name table, group table, and layout booleans for fields that live in mux registers.

Public symbols are `tegra_pinctrl_pm` and `tegra_pinctrl_probe()`.

## Control Flow
The header has no standalone control flow. SoC-specific files populate `tegra_pinctrl_soc_data` and call `tegra_pinctrl_probe()`. The common driver then uses group metadata to serve pinctrl group queries, mux changes, pinconf access, GPIO/SFIO switching, parked-bit clearing, and PM save/restore.

## Dependencies
The structures rely on Linux device, pinctrl, GPIO range, MMIO, and counted-flex-array infrastructure. Users include this header from the Tegra common implementation and every SoC-specific table file.

## Integration Points
The key integration point is the ABI between table macros in SoC files and the register access code in `pinctrl-tegra.c`. Fields with `-1` mark unsupported registers or bits; valid fields drive MMIO writes.

The SoC data also integrates the pinctrl driver with the matching Tegra GPIO driver through `gpio_compatible`, `ngpios`, and GPIO-numbered pins listed first.

## Risks
Bitfield widths in `struct tegra_pingroup` are compact and signed for many bit positions. Values outside the representable range or inconsistent `-1` handling can corrupt feature detection.

All GPIO-capable pins must be listed first and numbered like the GPIO controller. Violating that requirement breaks GPIO range mapping and GPIO request behavior.

The function enum values in SoC files must align exactly with the `functions` string table because the common driver compares numeric indexes and exposes strings to pinctrl consumers.

## Test/Build Signals
Build signals include all SoC pin table files compiling against the struct layout and common probe prototype.

Runtime signals include correct group/function counts, successful DT property mapping, GPIO range consistency with the Tegra GPIO node, and suspend/resume register backup covering all MMIO banks.
