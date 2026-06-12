# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh7269.c

## Purpose

`pfc-sh7269.c` describes the Renesas SH7269 pin function controller for the shared SuperH/Renesas `sh_pfc` pinctrl subsystem. It is a static hardware description: it enumerates GPIO data, direction, function selector, and public function-mark IDs, maps those marks to legal register selector values, lists GPIO-capable pins, exposes alternate peripheral functions through legacy function-GPIO entries, and describes the SH7269 control and data registers.

The file does not probe hardware directly. Its exported `sh7269_pinmux_info` object is consumed by common PFC code so board setup can request GPIO direction, GPIO data access, or peripheral pin muxing for the SH7269 package.

## Important APIs and Data Structures

- The main anonymous `enum` defines all pinmux IDs used by the tables: `PINMUX_DATA_*` ranges for GPIO data bits, `PINMUX_INPUT_*` and `PINMUX_OUTPUT_*` ranges for direction states, `PINMUX_FUNCTION_*` values for mode-register field choices such as `PB22MD_000`, and `PINMUX_MARK_*` symbols for public peripheral functions.
- `pinmux_data[]` is the central legality map. Each `PINMUX_DATA()` entry binds a GPIO data symbol or function mark to the register selector symbols needed to realize it. Many entries encode one alternate pin route, such as LCD data on PG or PJ pins, CAN routes, SCIF routes, SSI, SPI, video input, SD, and timer signals.
- `pinmux_pins[]` exposes GPIO pins using `PINMUX_GPIO()`. It covers ports A, B, C, D, E, F, G, and J. Port H symbols exist in the enum because Port H data is connected to the port register, but Port H is deliberately not exposed as normal GPIO pins in this array. Port I is marked as not present.
- `PINMUX_FN_BASE` separates normal GPIO pins from function-GPIO identifiers in the legacy API.
- `pinmux_func_gpios[]` exposes named alternate functions with `GPIO_FN()`. The list includes interrupt inputs, PINT pins, watchdog overflow, CAN, DMA request/acknowledge, A/D trigger, BSC address/data/control signals, timer I/O, SCIF0-7, RSPI, I2C, SSI/audio, SIOF, SPDIF, flash, digital video input, LCD output, SD card, and PWM-style LCD/display signals.
- `pinmux_config_regs[]` describes the SH7269 PFC control registers. It uses both `PINMUX_CFG_REG()` for regular fixed-width fields and `PINMUX_CFG_REG_VAR()` for registers with reserved holes or mixed field widths. Register names include `PAIOR0`, `PBCR*`, `PBIOR*`, `PCCR*`, `PCIOR0`, `PDCR*`, `PDIOR0`, `PECR*`, `PEIOR0`, `PFCR*`, `PFIOR*`, `PGCR*`, `PGIOR*`, `PHCR*`, `PJCR*`, and `PJIOR*`.
- `pinmux_data_regs[]` maps GPIO data registers such as `PADR0`, `PBDR1/0`, `PCDR0`, `PDDR0`, `PEDR0`, `PFDR1/0`, `PGDR1/0`, and `PJDR1/0` to individual `*_DATA` IDs, using zeros for reserved or unavailable bits.
- `sh7269_pinmux_info` is the exported `struct sh_pfc_soc_info`. It names the SoC `"sh7269_pfc"` and supplies input/output/function ranges, pin descriptors, function GPIO descriptors, config registers, data registers, and `pinmux_data[]`.

## Control Flow

Runtime behavior is table-driven through the common `sh_pfc` implementation:

1. Platform code selects `sh7269_pinmux_info` for SH7269.
2. The common PFC driver registers the pins from `pinmux_pins[]` and classifies enum values with the `input`, `output`, and `function` ranges in the SoC info.
3. A GPIO direction request resolves to an input or output enum value and then to an I/O-register field in `pinmux_config_regs[]`.
4. A GPIO read or write resolves a pin's `*_DATA` symbol to the corresponding bit in `pinmux_data_regs[]`.
5. A peripheral mux request through the legacy function-GPIO interface resolves a `GPIO_FN()` name to a mark, checks `pinmux_data[]`, and writes the required `PBCR`/`PCCR`/`PDCR`/other control-register selector values.
6. Register programming and locking are handled outside this file by the shared PFC core.

There are no local runtime callbacks, no local probe routine, and no local IRQ or bias helpers.

## Dependencies

- Includes `<linux/kernel.h>` for kernel utility macros and types.
- Includes `<cpu/sh7269.h>` for SH7269 CPU/platform pin definitions used by the SuperH build.
- Includes local `"sh_pfc.h"` for all Renesas PFC data structures and macros, including `PINMUX_DATA`, `PINMUX_GPIO`, `GPIO_FN`, `PINMUX_CFG_REG`, `PINMUX_CFG_REG_VAR`, `PINMUX_DATA_REG`, `GROUP`, `ARRAY_SIZE`, and `struct sh_pfc_soc_info`.
- Depends on the shared `sh_pfc` core to interpret the tables, expose pins/functions to users, and perform MMIO register updates.

## Integration Points

- `sh7269_pinmux_info` is the only exported integration object from this file. The common Renesas/SuperH PFC glue must reference it when registering the SH7269 PFC.
- Function names in `pinmux_func_gpios[]` are external ABI for board code using the older function-GPIO naming model. Names such as `SCIF*`, `RSPI`, `I2C`, `SSI`, `DV_*`, `LCD_*`, `SD_*`, `IRQ*`, and `PINT*` must remain stable.
- Register descriptors integrate directly with the hardware address map in the `0xfffe38xx` and `0xfffe39xx` ranges. The common core relies on these tables for both mux mode and direction control.
- GPIO data integration is split by port and high/low data registers; consumers see logical GPIOs while the core uses `pinmux_data_regs[]` to reach the correct bit.
- Alternate pin routes are modeled by distinct marks, for example LCD data can be routed through PG or PJ signals and CAN/RSPI signals can appear on different ports. Board setup must pick the route that matches the physical design.

## Risks

- The file is dense and manually synchronized. A new or changed mark must align across the enum, `pinmux_data[]`, `pinmux_func_gpios[]`, and the relevant control-register field.
- `PINMUX_CFG_REG_VAR()` descriptors contain reserved holes and mixed field widths. A width or ordering mistake shifts subsequent fields and can program unrelated pins.
- Port H is unusual: comments state it has no data register and its data is connected to the port register, while normal GPIO exposure skips Port H. Treating Port H like the other ports would likely create invalid data-register mappings.
- Port I is not on the device; accidentally adding Port I pins would expose nonexistent hardware.
- Several peripherals share pads through multi-bit mode fields. Wrong selector combinations may compile cleanly but route a signal to the wrong physical pin.
- Function-GPIO names are consumed outside this file, so renaming them can break board code even if the tables still build.

## Test and Build Signals

- A kernel build including SH7269 PFC support should catch undefined enum symbols, malformed `PINMUX_DATA()` entries, and invalid register descriptor syntax.
- Runtime registration should expose a PFC named `sh7269_pfc` with GPIO pins for ports A/B/C/D/E/F/G/J and the expected `GPIO_FN()` function names.
- GPIO smoke tests should cover one pin in each populated data-register bank, especially split banks such as B, F, G, and J.
- Mux validation should request representative shared functions: one IRQ/PINT route, one SCIF route, one RSPI or I2C route, one LCD PG/PJ data route, one SD route, and one video-input route.
- Hardware testing should verify that reserved fields and zero holes in config/data registers do not get exposed as usable pins.
