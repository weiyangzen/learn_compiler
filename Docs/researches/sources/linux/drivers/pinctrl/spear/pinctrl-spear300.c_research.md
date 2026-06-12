# Research: sources/linux/drivers/pinctrl/spear/pinctrl-spear300.c

## Purpose

This file is the SPEAr300-specific pinmux driver layer. It extends the common SPEAr3xx pinctrl data with SPEAr300 board/application modes, SoC-specific pin groups, and functions. It registers a platform driver for `st,spear300-pinmux` and reuses the shared `spear3xx_machdata` object from the common SPEAr3xx implementation.

The file describes hardware modes such as NAND, NOR, photo frame, IP phone, Wi-Fi phone, ATA/PABX, camera/LCD combinations, and then maps peripheral functions onto muxed pins within those modes.

## Important APIs/Data Structures

- Register offsets are `PMX_CONFIG_REG` at `0x00` and `MODE_CONFIG_REG` at `0x04`.
- Mode bit macros such as `NAND_MODE`, `NOR_MODE`, `PHOTO_FRAME_MODE`, and camera/LCD mode bits are wrapped in `struct spear_pmx_mode` instances.
- `spear300_pmx_modes` lists the supported mode descriptors for the shared pinctrl core.
- SoC-specific groups include FSMC two-chip/four-chip, CLCD LCD/photo-frame modes, TDM, I2C clock, lower/upper camera groups, DAC, I2S, SDHCI 4-bit/8-bit, and GPIO1 ranges.
- `spear300_pingroups` combines `SPEAR3XX_COMMON_PINGROUPS` with SPEAr300-specific groups.
- `spear300_functions` combines `SPEAR3XX_COMMON_FUNCTIONS` with SPEAr300-specific functions.
- `spear300_pinctrl_probe` mutates the shared `spear3xx_machdata` to point at SPEAr300 groups, functions, and mode descriptors before calling `spear_pinctrl_probe`.

## Control Flow

The static declarations define the mode table, mux register metadata, pin groups, and functions. At `arch_initcall`, `spear300_pinctrl_init` registers the platform driver. Matching a device-tree node with `st,spear300-pinmux` calls `spear300_pinctrl_probe`.

Probe fills `spear3xx_machdata.groups`, `.ngroups`, `.functions`, and `.nfunctions` with SPEAr300 arrays. It disables inherited GPIO pingroups by setting `.gpio_pingroups = NULL` and `.ngpio_pingroups = 0`, then enables mode support and attaches `spear300_pmx_modes`. `pmx_init_addr(&spear3xx_machdata, PMX_CONFIG_REG)` initializes relative mux register addresses for groups that use sentinel or base-relative register values. Finally, the generic SPEAr probe registers the controller.

## Dependencies

The file depends on Linux platform/init headers and `pinctrl-spear3xx.h`. It uses common SPEAr3xx exported pin groups, functions, and `spear3xx_machdata`, plus generic helpers/macros including `pmx_init_addr`, `spear_pinctrl_probe`, `SPEAR3XX_COMMON_PINGROUPS`, `SPEAR3XX_COMMON_FUNCTIONS`, and the SPEAr pinctrl structures.

Only listed source files were used for this report; the internals of shared helpers are inferred from call sites.

## Integration Points

- Device tree binds through `st,spear300-pinmux`.
- The file integrates with `pinctrl-spear3xx.c`/`.h` by reusing common pins, groups, functions, and machine data.
- Board pinctrl state can select common SPEAr3xx functions and SPEAr300-specific functions.
- Board mode selection is exposed through `.modes_supported = true` and `spear300_pmx_modes`, so mode configuration is part of mux selection.
- The mode register and pinmux register are separate, which lets a selected group depend on the active hardware application mode.

## Risks

- `spear3xx_machdata` is a shared global object modified by the SPEAr300 probe. If multiple SPEAr3xx pinctrl variants were somehow instantiated in one kernel image/device tree at the same time, mutation order would matter.
- GPIO pingroups are explicitly nulled for SPEAr300, unlike SPEAr310/320. That difference must be intentional; otherwise GPIO mux request handling may be missing for common groups.
- Mode masks and values are tightly coupled to the hardware mode register. An incorrect mode descriptor can route many groups incorrectly.
- Several mode names describe board/application configurations rather than simple peripherals; board DTS authors must choose names accurately.
- Static pin tables overlap by design. Invalid simultaneous function selections must be prevented by board configuration and the generic core.

## Test/Build Signals

- Build coverage should include the SPEAr300 driver and common SPEAr3xx source to catch exported symbol mismatches.
- Boot testing should verify that `st,spear300-pinmux` probes, mode support is enabled, and common plus SPEAr300-specific functions appear.
- Tests should exercise at least one mode-dependent peripheral combination, such as camera/LCD or SDHCI width selection.
- Since GPIO pingroups are disabled, GPIO request behavior for common pads should be checked against expected SPEAr300 hardware behavior.
