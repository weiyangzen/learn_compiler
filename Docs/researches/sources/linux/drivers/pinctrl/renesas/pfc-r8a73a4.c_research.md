# Research: sources/linux/drivers/pinctrl/renesas/pfc-r8a73a4.c

## Purpose

`pfc-r8a73a4.c` is the Renesas R8A73A4 SoC pin function controller description consumed by the shared SuperH/R-Mobile PFC driver. It does not probe hardware by itself. Instead, it exports `r8a73a4_pinmux_info`, a `struct sh_pfc_soc_info` table that describes the SoC pins, GPIO-capable port states, alternate function marks, pin groups, function names, configuration registers, data registers, IRQ-capable pins, pull-bias support, and the mapping from logical pin number to PORTCR register offset.

The file is mostly declarative. Its correctness depends on every generated enum value, `PINMUX_DATA()` tuple, group array, register bit table, and IRQ map matching the R8A73A4 hardware manual and the expectations of the common Renesas pinctrl core.

## Important APIs and Data Structures

- `CPU_ALL_PORT(fn, pfx, sfx)` enumerates the non-contiguous R8A73A4 port set, covering ports 0-30, 32-40, 64-85, 96-126, 128-134, 160-178, 192-222, 224-250, 256-283, 288-308, and 320-329. It feeds the `PORT_ALL()`-style macro expansion used in the enum and GPIO data tables.
- The main anonymous `enum` defines `PINMUX_*` ranges, GPIO data/input/output states, function selector states (`PORTx_FN_IN`, `PORTx_FN_OUT`, `PORTx_FN0` through `PORTx_FN7`), module select states for `MSEL1CR`, `MSEL3CR`, `MSEL4CR`, `MSEL5CR`, and `MSEL8CR`, then all public mark IDs such as `LCDD*`, `DU0_*`, `SCIFA*`, `SCIFB*`, `MMC*`, `SDHI*`, and `IRQ*`.
- `pinmux_data[]` is the central validation matrix. Each `PINMUX_DATA(mark, PORTx_FNy, optional MSEL...)` entry links a public function mark to a port function selector and any required module-select bits.
- `pinmux_pins[]` lists the actual `struct sh_pfc_pin` entries. Most pins are `SH_PFC_PIN_CFG_INPUT | SH_PFC_PIN_CFG_OUTPUT | SH_PFC_PIN_CFG_PULL_UP_DOWN`; pins 74 and 288 are output-only.
- `pinmux_groups[]` binds per-device pins and mux marks into `struct sh_pfc_pin_group` records. It includes 58 single-pin IRQC groups, MMC0/MMC1 groups with 1/4/8-bit bus subsets, SCIFA0/1, SCIFB0-3 with alternate `_b` placements, and SDHI0-2 groups.
- `pinmux_functions[]` exposes the function names available to pinctrl consumers: `irqc`, `mmc0`, `mmc1`, `scifa0`, `scifa1`, `scifb0`, `scifb1`, `scifb2`, `scifb3`, `sdhi0`, `sdhi1`, and `sdhi2`.
- `pinmux_config_regs[]` describes all PORTCR registers and module-select registers. PORTCR entries point at addresses under `0xe6050000`, `0xe6051000`, `0xe6052000`, and `0xe6053000`; MSEL entries describe selector bits at `0xe605800c`, `0xe6058020`, `0xe6058024`, `0xe6058028`, and `0xe6058034`.
- `pinmux_data_regs[]` maps data register bits to `PORTx_DATA` enum values for the L, D, R, and U port banks.
- `pinmux_irqs[]` maps GPIO IRQ numbers to pins for IRQ0-IRQ57.
- `r8a73a4_pfc_ops` installs common `rmobile_pinmux_get_bias` and `rmobile_pinmux_set_bias` callbacks and the local `r8a73a4_pin_to_portcr()` helper.

## Control Flow

There is no runtime control loop in this file. At build time, macros expand static C tables. At runtime, the Renesas PFC core receives `r8a73a4_pinmux_info` from the SoC matching layer, then:

1. Uses the `input`, `output`, and `function` enum ranges to classify pinmux states.
2. Looks up pins in `pinmux_pins[]` to determine valid direction and bias capabilities.
3. Resolves requested pinctrl groups and functions through `pinmux_groups[]`, each function's group-name array, and `pinmux_functions[]`.
4. Validates each requested mark through `pinmux_data[]`, then programs the associated PORT function selector and any needed MSEL bits through `pinmux_config_regs[]`.
5. Reads or writes GPIO data through `pinmux_data_regs[]`.
6. Uses `pinmux_irqs[]` when GPIO pins are used as interrupt sources.
7. Calls `r8a73a4_pin_to_portcr(pin)` when bias or port-control code needs a PORTCR offset. The helper indexes `r8a73a4_portcr_offsets[pin >> 5]` and adds the pin number.

## Dependencies

- Linux headers: `<linux/io.h>`, `<linux/kernel.h>`, and `<linux/pinctrl/pinconf-generic.h>`.
- Local Renesas PFC interface: `"sh_pfc.h"` provides `struct sh_pfc_soc_info`, `struct sh_pfc_pin`, `struct sh_pfc_pin_group`, `struct sh_pfc_function`, `struct pinmux_cfg_reg`, `struct pinmux_data_reg`, `struct pinmux_irq`, and the macro layer such as `PORTCR`, `PINMUX_DATA`, `PINMUX_CFG_REG`, `PINMUX_DATA_REG`, `SH_PFC_PIN_GROUP`, `SH_PFC_FUNCTION`, and `BUS_DATA_PIN_GROUP`.
- Shared R-Mobile bias helpers: `rmobile_pinmux_get_bias` and `rmobile_pinmux_set_bias`.
- Kernel array helpers such as `ARRAY_SIZE`.

## Integration Points

- The exported symbol-like object `r8a73a4_pinmux_info` is the integration contract for the common Renesas pinctrl driver.
- Device tree or board pinctrl data must use function and group names exactly as listed in the function group arrays, such as `mmc0_data8`, `scifb2_data_b`, `sdhi0_cd`, or `irqc_irq57`.
- Module-select bits are embedded in `PINMUX_DATA()` entries, so alternate placements such as `SCIFB1`, `SCIFB2`, `SCIFB3`, PDM, and STM/SDHI variants depend on both the port function field and the relevant MSEL bit values.
- Bias integration depends on `pinmux_pins[]` capability flags and on `r8a73a4_pin_to_portcr()` returning offsets compatible with the PORTCR addresses registered in `pinmux_config_regs[]`.
- IRQ integration is split between public pinctrl groups (`irqc_irq*`) and `pinmux_irqs[]`, which lets GPIO/IRQ code know which pins correspond to IRQ lines.

## Risks

- The port number space is sparse. Adding a pin or changing `CPU_ALL_PORT()` without updating `pinmux_pins[]`, PORTCR entries, data registers, and the port-offset table can silently misalign enum values and hardware registers.
- `r8a73a4_pin_to_portcr()` directly indexes `r8a73a4_portcr_offsets[pin >> 5]` without range checking. The core must only call it for valid pins described by this SoC table.
- Many mux choices require MSEL dependencies. Missing or wrong `MSEL*` arguments can select the requested PORT function while routing the signal to a different physical pad or shared peripheral mode.
- Function names and group names are ABI-like strings for pinctrl users. Renaming them breaks device tree or board data even if the underlying pins are unchanged.
- `pinmux_data_regs[]` contains many zero placeholders for reserved or nonexistent bits. Reordering bit lists is high risk because GPIO data read/write polarity and bit position are table-driven.
- IRQ numbering differs from physical pin numbering; the comments in `pinmux_irqs[]` are important sanity checks for IRQ0-IRQ57.

## Test and Build Signals

- Compile coverage should come from building the Renesas pinctrl driver with R8A73A4 support enabled. Syntax errors, missing enum marks, malformed macro arguments, or array type mismatches surface at build time.
- Runtime smoke signals are successful registration of the `r8a73a4_pfc` SoC info, successful lookup of expected group/function names, and successful GPIO direction/bias operations on pins with matching capability flags.
- Hardware or board-level validation should exercise representative muxes from each high-risk family: IRQC pins, MMC0/MMC1 bus-width variants, SCIFA/SCIFB alternate placements, and SDHI data/control/card-detect/write-protect groups.
- Bias testing should include normal bidirectional pins and the output-only pins 74 and 288 to confirm unsupported configurations are rejected by the common core.
