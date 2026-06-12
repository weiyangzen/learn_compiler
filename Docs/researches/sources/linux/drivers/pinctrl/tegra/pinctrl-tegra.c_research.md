# Research: sources/linux/drivers/pinctrl/tegra/pinctrl-tegra.c

## Purpose
This file is the shared NVIDIA Tegra pinmux/pinconf driver implementation. It converts SoC-specific `struct tegra_pinctrl_soc_data` tables into Linux pinctrl groups, functions, mux programming, group pin configuration, GPIO range handling, parked-bit cleanup, and suspend/resume register save/restore.

## Important APIs/Data Structures
The central runtime object is `struct tegra_pmx`, defined in `pinctrl-tegra.h`. It holds the SoC table, pinctrl descriptor, MMIO banks, backup register image, generated function/group lists, GPIO range, and per-group GPIO/SFIO state.

Primary entry point: `tegra_pinctrl_probe()`. Exported PM ops: `tegra_pinctrl_pm`, created with `DEFINE_NOIRQ_DEV_PM_OPS()`.

Operation tables are `tegra_pinctrl_ops`, `tegra_pinmux_ops`, and `tegra_pinconf_ops`. DT properties are mapped through `cfg_params[]`, using `TEGRA_PINCONF_PACK()` values.

## Control Flow
`tegra_pinctrl_probe()` allocates `tegra_pmx`, stores the SoC data, builds runtime function-to-group lists by scanning every mux-capable group, initializes a GPIO range, counts/maps all MMIO resources as register banks, allocates a suspend backup buffer, registers with pinctrl, clears parked bits, optionally adds a legacy GPIO range, and stores driver data.

DT mapping walks child nodes. Each subnode may have optional `nvidia,function`, zero or more numeric config properties, and mandatory `nvidia,pins`. The parser reserves maps and emits mux/config maps through pinctrl utility helpers.

Mux selection checks that a group supports muxing and that the requested function appears in the group's four hardware function slots, then writes the slot index into the mux register. On SoCs with `sfsel_in_mux`, pinmux selection also sets the SFIO bit.

GPIO request/free paths only do work on SoCs with `sfsel_in_mux`. GPIO request clears the SFIO bit and remembers whether it was set; GPIO free restores the prior SFIO state.

Group pinconf get/set resolves a Tegra-specific config parameter to a bank/register/bit/width via `tegra_pinconf_reg()`. Set validates lock semantics and field width before writing. Per-pin pinconf operations are explicitly unsupported.

Suspend copies every register word from every MMIO bank into `backup_regs` and forces pinctrl sleep. Resume restores all saved words and flushes writes.

## Dependencies
This file depends on Linux OF, platform, MMIO, pinctrl, pinmux, pinconf, pinctrl-utils, seq_file/debugfs, and PM infrastructure. It consumes SoC tables from files such as `pinctrl-tegra114.c` and `pinctrl-tegra124.c`.

The code assumes platform resources are laid out as one or more MMIO banks whose sizes can be used for suspend backup sizing.

## Integration Points
Per-SoC drivers call `tegra_pinctrl_probe()` with a populated `struct tegra_pinctrl_soc_data`. Their platform drivers generally bind to SoC-specific `nvidia,*-pinmux` compatible strings.

Pinctrl consumers use Tegra-specific DT properties under pinctrl states, including `nvidia,pins`, `nvidia,function`, `nvidia,pull`, `nvidia,tristate`, `nvidia,enable-input`, drive strength fields, slew fields, and related options.

GPIO integration uses `gpio-ranges` when provided by the GPIO node; otherwise, for older device trees, the driver adds a range covering `soc->ngpios`.

## Risks
The driver encodes many optional register fields. If a SoC table marks an unsupported register/bit incorrectly, pinconf can write the wrong field or reject valid DT state.

Function list construction assumes each mux group has four possible function slots. SoC table enum order must match the string table because mux hardware stores a slot index but pinctrl APIs use function indexes.

Suspend backup size is computed from resource sizes in bytes but consumed as a `u32` array. This matches the current allocation/write pattern but depends on register resources being word-addressable.

`LOCK` config cannot be cleared once set; bad DT can permanently lock a field until reset.

## Test/Build Signals
Build signals include successful linking of per-SoC objects against `tegra_pinctrl_probe()` and `tegra_pinctrl_pm`.

Runtime validation includes successful registration of pinctrl, valid DT state parsing, expected debugfs group dumps when enabled, GPIO range behavior with and without `gpio-ranges`, parked bits cleared during probe, and register restore across suspend/resume.
