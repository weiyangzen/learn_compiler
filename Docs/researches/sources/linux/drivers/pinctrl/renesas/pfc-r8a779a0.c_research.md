# Research: sources/linux/drivers/pinctrl/renesas/pfc-r8a779a0.c

## Purpose

This file is the Renesas R-Car V3U (`r8a779a0`) SoC-specific Pin Function Controller description. It exports `r8a779a0_pinmux_info` for the shared Renesas `sh_pfc` pinctrl core. The source is almost entirely static hardware-description data: pin capabilities, GPIO banks, alternate functions, mux register fields, drive-strength registers, bias registers, and I/O voltage control mapping.

The covered pin surface is much larger than older R-Car Gen3 files: GPIO banks 0 through 9, six AVB Ethernet channels, eight CANFD channels, MMC/QSPI, HSCIF/SCIF, MSIOF0 through MSIOF5, I2C0 through I2C6, display output, external interrupts, timers, TPU outputs, and non-GPIO reset/debug pins.

## Important APIs and Data Structures

- `CFG_FLAGS` combines `SH_PFC_PIN_CFG_DRIVE_STRENGTH` and `SH_PFC_PIN_CFG_PULL_UP_DOWN`, reflecting that most pins support both drive strength and bias configuration.
- `CPU_ALL_GP(fn, sfx)` describes the SoC GPIO banks and per-pin capabilities. Some ranges add `SH_PFC_PIN_CFG_IO_VOLTAGE_18_33` or `SH_PFC_PIN_CFG_IO_VOLTAGE_25_33`, especially MMC/QSPI-related banks and AVB banks.
- `CPU_ALL_NOGP(fn)` declares non-GPIO pins such as `PRESETOUT#`, `EXTALR`, and debug/low-power reset pins with bias support.
- `GPSR*`, `IP*SR*`, and `MOD_SEL2_*` macros model GPSR GPIO/function selection, IPSR alternate-function fields, and module-select variants. These macros are reused for enum construction, mark IDs, and register tables by redefining `F_()` and `FM()`.
- The enum block defines pinmux data IDs, function IDs, and mark IDs for the shared pinmux core.
- `pinmux_data[]` is the central mapping from marks/functions to hardware register encodings. It uses direct single-function entries, `PINMUX_IPSR_GPSR`, `PINMUX_IPSR_MSEL`, and `PINMUX_IPSR_PHYS` entries for muxed and physical alias cases.
- `pinmux_pins[]` publishes generated GPIO and non-GPIO pin descriptors.
- `<group>_pins[]` and `<group>_mux[]` arrays define named pin groups for AVB0 through AVB5, CANFD0 through CANFD7, display, HSCIF, I2C, external interrupts, MMC, MSIOF, PWM, QSPI, SCIF, TMU, and TPU.
- `pinmux_groups[]` converts the group arrays into `struct sh_pfc_pin_group`, including bus-width groups such as `mmc_data1/4/8`, `qspi0_data2/4`, and `qspi1_data2/4`.
- `<function>_groups[]` arrays and `pinmux_functions[]` publish the device-tree-facing function names and supported groups.
- `pinmux_config_regs[]` lists GPSR and IPSR registers across multiple register windows (`0xe605...` and `0xe606...`) plus `MOD_SEL2` at `0xe6050900`.
- `pinmux_drive_regs[]` describes drive-strength bitfields for GPIO banks 0 through 9 using `PINMUX_DRIVE_REG`. Entries specify pin, bit shift, and field width.
- `pinmux_ioctrl_regs[]` lists POC voltage-control registers for banks 0, 1, 2, and 4 through 9, plus `TD1SEL0`.
- `r8a779a0_pin_to_pocctrl()` maps voltage-capable pins to their POC register and bit. It returns `-EINVAL` for pins without POC support.
- `pinmux_bias_regs[]` maps GPIO banks to `PUEN*` and `PUD*` pull-enable/pull-direction registers.
- `r8a779a0_pfc_ops` uses the SoC POC mapper and generic `rcar_pinmux_get_bias`/`rcar_pinmux_set_bias` helpers.

## Control Flow

This source has no probe function of its own. The shared Renesas PFC driver selects `r8a779a0_pinmux_info` for R-Car V3U and uses the supplied arrays as the runtime control model.

Pin muxing starts from a requested function/group name. The core looks up the group in `pinmux_groups[]`, follows its mux marks into `pinmux_data[]`, and programs the relevant GPSR, IPSR, and MOD_SEL2 fields from `pinmux_config_regs[]`. GPSR entries select GPIO versus peripheral function for each bank pin; IPSR entries select one of multiple alternate functions; MOD_SEL2 resolves function variants such as I2C and SCIF/HSCIF routing where the same IPSR value depends on a module-select field.

Pin configuration requests use the SoC info tables. Drive-strength configuration is serviced from `pinmux_drive_regs[]`, bias from `pinmux_bias_regs[]` via generic R-Car helpers, and I/O voltage through `r8a779a0_pin_to_pocctrl()`. The POC mapper checks pin ranges in order and assigns the matching POC register; the returned bit is `pin & 0x1f`, matching the GPIO bit position inside the bank.

## Dependencies

The file depends on Linux headers `errno.h`, `io.h`, and `kernel.h`, and on the Renesas shared pinctrl header `sh_pfc.h`. It relies heavily on macros and helper structures from the shared core: `PORT_GP_CFG_*`, `PIN_NOGP_CFG`, `PINMUX_CFG_REG`, `PINMUX_DRIVE_REG`, `PINMUX_BIAS_REG`, `SH_PFC_PIN_GROUP`, `BUS_DATA_PIN_GROUP`, `SH_PFC_FUNCTION`, `RCAR_GP_PIN`, `rcar_pinmux_get_bias`, and `rcar_pinmux_set_bias`.

The register addresses and field layouts are hardware-contract data for R-Car V3U. The file also depends on stable function and group names because board device trees use those strings to select pin states.

## Integration Points

- `r8a779a0_pinmux_info` is the exported SoC descriptor consumed by the common Renesas PFC platform code.
- Device tree pinctrl states bind to names from `pinmux_functions[]` and the associated group arrays, such as `avb*_rgmii`, `canfd*_data`, `hscif*_data`, `i2c*`, `mmc_data*`, `msiof*`, `qspi*_data*`, and `tmu_tclk*`.
- Pinconf drive strength, bias, and voltage options are exposed through `r8a779a0_pfc_ops` and the drive/bias/ioctrl tables.
- Peripheral drivers depend on the group definitions matching electrical signal bundles for Ethernet, CANFD, serial, storage, display, and timer interfaces.
- The `unlock_reg = 0x1ff` value is an integration detail for the core's protected-register write handling on this SoC family.

## Risks

- Register-table mistakes are high impact and hard to detect at compile time. Wrong addresses, field widths, or reserved-bit placement can misroute pins or write unintended hardware fields.
- `CPU_ALL_GP` has many per-pin capability exceptions. Overstating voltage or drive support can expose invalid pinconf operations; understating support can hide valid board configurations.
- `r8a779a0_pin_to_pocctrl()` uses range checks across non-contiguous voltage-capable subsets. A missing or overly broad range would return the wrong POC register.
- Function and group strings are effectively ABI for device trees. Renaming groups or changing bus-width naming breaks existing board descriptions.
- `PINMUX_IPSR_MSEL` and `PINMUX_IPSR_PHYS` entries couple IPSR choices to module-select bits and physical aliases. Mistakes can produce valid-looking but electrically wrong muxes.
- The large repeated AVB and bias/drive tables are prone to copy-paste errors between banks, especially comments that look correct while the `RCAR_GP_PIN()` or register offset is wrong.

## Test and Build Signals

- Building the kernel with Renesas pinctrl support and the R-Car V3U PFC object enabled catches macro expansion, enum, and initializer failures.
- Device-tree compilation and boot-time pinctrl logs can catch unknown function/group names or failed state application.
- Runtime inspection through pinctrl debugfs should show `r8a779a0_pfc` with the expected pins, groups, and functions.
- Hardware smoke tests should cover one path from each major table family: MMC/QSPI, HSCIF/SCIF, I2C with module-select variants, AVB, CANFD, PWM/TMU/TPU, and display.
- Pinconf tests should exercise pull-up, pull-down, disabled bias, drive-strength values, and POC voltage switching on supported banks; unsupported pins should fail cleanly.
- Regression review should compare GPSR/IPSR/MOD_SEL, drive, bias, and POC tables against the SoC manual or a known-good upstream source because ordinary unit tests cannot validate most electrical routing.
