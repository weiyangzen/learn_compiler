# Research: sources/linux/drivers/pinctrl/renesas/pfc-r8a779h0.c

## Purpose

`pfc-r8a779h0.c` describes the Renesas R-Car V4M/R8A779H0 pin function controller for the shared Renesas `sh_pfc` pinctrl driver. It is mostly declarative SoC metadata: it enumerates GPIO-backed and special non-GPIO pins, maps alternate peripheral functions to physical pins, groups pins into Linux pinctrl-visible groups/functions, and describes the memory-mapped registers used for muxing, drive strength, pull-up/down bias, and I/O voltage control.

The file covers GPIO banks 0 through 7 plus non-GPIO VDDQ pins for AVB voltage domains. Major exposed peripherals include audio clocks, AVB0/1/2 Ethernet, CANFD0-3, HSCIF/SCIF serial, I2C0-3, external interrupt pins, MMC/SD, MSIOF0-5, PCIe clock request, PWM0-4, QSPI0/1, SSI, and TPU outputs.

## Important APIs/Data Structures

- `CFG_FLAGS`, `CPU_ALL_GP(fn, sfx)`, and `CPU_ALL_NOGP(fn)` define the SoC's pin inventory and default pin configuration capabilities. Most GPIO pins advertise drive-strength and pull-up/down support, selected banks also advertise `SH_PFC_PIN_CFG_IO_VOLTAGE_18_33`, and the three `VDDQ_AVB*` non-GPIO pins advertise `SH_PFC_PIN_CFG_IO_VOLTAGE_18_25`.
- The GPSR and IPSR helper macros, such as `GPSR0_18` and `IP0SR0_31_28`, bind human-readable signal names to GPSR GPIO/function selector fields and IPSR alternate-function fields.
- The large anonymous enum produced from `PINMUX_FUNCTION_BEGIN`, `PINMUX_MARK_BEGIN`, and generated `GP_ASSIGN_LAST()`/`NOGP_ALL()` symbols is the compact ID namespace consumed by the PFC core.
- `pinmux_data[]` maps each function mark to the GPSR/IPSR/MOD_SEL selectors needed to enable it. Entries are mostly `PINMUX_IPSR_GPSR()`, with module-selector alternatives routed through the `MOD_SEL4` register.
- `pinmux_pins[]` is the exported physical pin inventory, built from `PINMUX_GPIO_GP_ALL()` and `PINMUX_NOGP_ALL()`.
- Each `<group>_pins[]` and `<group>_mux[]` pair describes one named pinctrl group. The pin arrays use `RCAR_GP_PIN(bank, offset)` identifiers and the mux arrays use matching `*_MARK` symbols.
- `pinmux_groups[]` publishes all groups with `SH_PFC_PIN_GROUP()` and bus-width helpers such as `BUS_DATA_PIN_GROUP(mmc_data, 1/4/8)` and `BUS_DATA_PIN_GROUP(qspi*_data, 2/4)`.
- `pinmux_functions[]` collects group-name arrays into Linux-visible functions, including `avb0`, `avb1`, `avb2`, `canfd*`, `hscif*`, `i2c*`, `intc_ex`, `mmc`, `msiof*`, `pcie`, `pwm*`, `qspi*`, `scif*`, `ssi`, and `tpu`.
- `pinmux_config_regs[]` describes GPSR0-7, IPSR registers per bank, and `MOD_SEL4`. These tables provide register addresses, field widths, reserved holes, and legal mux IDs.
- `pinmux_drive_regs[]` maps individual pins to `DRV*CTRL*` register fields and bit widths for drive-strength control.
- `pinmux_ioctrl_regs[]` lists POC voltage-control registers, while `r8a779h0_pin_to_pocctrl()` maps eligible pins or VDDQ pins to a POC register and bit.
- `pinmux_bias_regs[]` maps PUEN/PUD register pairs for banks 0 through 7 to pins, with unsupported bits represented as `SH_PFC_PIN_NONE`.
- `r8a779h0_pin_ops` wires `.pin_to_pocctrl`, `.get_bias = rcar_pinmux_get_bias`, and `.set_bias = rcar_pinmux_set_bias` into the common PFC core.
- `r8a779h0_pinmux_info` is the exported `struct sh_pfc_soc_info` consumed by the Renesas pinctrl platform glue.

## Control Flow

This file has very little procedural logic. During device probe, the surrounding Renesas PFC driver selects `r8a779h0_pinmux_info` as SoC match data, then registers pins, groups, functions, config registers, drive registers, bias registers, and I/O-control registers with the generic PFC/pinctrl core.

When a device-tree pinctrl state requests a function and group, the core resolves the function name through `pinmux_functions[]`, resolves the group through `pinmux_groups[]`, then walks each group's mux marks through `pinmux_data[]`. The resulting GPSR, IPSR, and MOD_SEL fields are written using the descriptors in `pinmux_config_regs[]`.

Pin configuration requests take parallel table-driven paths. Drive-strength requests use `pinmux_drive_regs[]`; pull-up/down requests call the common R-Car bias helpers through `r8a779h0_pin_ops` and use `pinmux_bias_regs[]`; voltage requests call `r8a779h0_pin_to_pocctrl()` to locate the POC register bit for supported pins.

## Dependencies

The file includes `<linux/errno.h>`, `<linux/io.h>`, and `<linux/kernel.h>` for error codes, MMIO declarations, kernel types, and `ARRAY_SIZE`. It depends heavily on `"sh_pfc.h"` for all Renesas PFC data structures and macros, including `struct sh_pfc_soc_info`, `struct sh_pfc_pin_group`, `struct sh_pfc_function`, `PINMUX_CFG_REG*`, `PINMUX_DRIVE_REG`, `PINMUX_BIAS_REG`, `PINMUX_IPSR_GPSR`, `SH_PFC_PIN_GROUP`, `SH_PFC_FUNCTION`, `RCAR_GP_PIN`, `SH_PFC_PIN_CFG_*`, and R-Car bias helpers.

The implementation assumes the shared PFC core knows how to unlock protected writes using `.unlock_reg = 0x1ff`, interpret R-Car GPIO pin IDs, apply group/function selections, and expose pinconf operations to Linux pinctrl clients.

## Integration Points

The primary integration point is `r8a779h0_pinmux_info`. The Renesas pinctrl glue and Kconfig/Makefile path build and associate this descriptor with the R8A779H0 PFC device.

Device-tree board files integrate through the function and group names declared here. Examples include `avb0_rgmii`, `avb1_mii`, `canfd0_data`, `hscif3_data_b`, `i2c2`, `mmc_data8`, `qspi0_data4`, `scif1_ctrl_a`, `ssi_ctrl`, and `tpu_to3_b`. These names are ABI-like because board pinctrl states refer to them directly.

The register tables integrate with the PFC hardware register map around `0xE6050000` and `0xE6060000`. GPSR registers select GPIO versus peripheral mode, IPSR registers select the alternate signal, `MOD_SEL4` disambiguates shared routes, `DRV*CTRL*` controls drive strength, PUEN/PUD controls bias, and POC registers control supported I/O voltage domains.

## Risks

- Table consistency is the main risk. Every `<group>_pins[]` array must match the corresponding `<group>_mux[]` array in length and signal order.
- Register field descriptions must match the hardware manual exactly. A reserved-hole or field-width error in `PINMUX_CFG_REG_VAR()` can shift every later selector in the same register.
- Several physical pins carry multiple possible functions, especially serial, PWM, TPU, CANFD, and AVB MII/RGMII alternatives. Wrong `*_MARK` values can silently select the wrong peripheral route while compiling cleanly.
- The POC mapping is deliberately sparse. Unsupported pins return `-EINVAL`; accidentally advertising voltage control without a valid `r8a779h0_pin_to_pocctrl()` mapping would produce pinconf failures.
- Bias tables contain many `SH_PFC_PIN_NONE` holes. Pull-up/down support must not be assumed for reserved offsets or pins outside these maps.
- `VDDQ_AVB0/1/2` are non-GPIO voltage-domain controls rather than ordinary pads. Treating them like regular pins would be a board-level integration error.
- Group and function names are consumed by device trees. Renaming them would break board descriptions even if the C code still compiles.

## Test/Build Signals

- Compile coverage should include a kernel configuration with `CONFIG_PINCTRL_PFC_R8A779H0` enabled so `r8a779h0_pinmux_info` and all generated macros are type-checked.
- Static review should verify that all `SH_PFC_PIN_GROUP()` entries have matching `<name>_pins[]` and `<name>_mux[]` declarations, and that all group strings in `*_groups[]` correspond to groups in `pinmux_groups[]`.
- Runtime smoke tests should confirm the PFC device probes, pin groups/functions appear in pinctrl debugfs, and representative device-tree pinctrl states apply without unresolved group/function names.
- Hardware validation should cover one group per major register path: GPSR/IPSR-only groups such as I2C, MOD_SEL alternatives such as TPU/PWM/serial routes, AVB MII/RGMII groups, MMC bus-width groups, and QSPI data-width groups.
- Pinconf validation should exercise drive-strength changes through `DRV*CTRL*`, pull-up/down changes through PUEN/PUD, and voltage control for GP banks 0/1/3/4 plus `VDDQ_AVB*` pins.
