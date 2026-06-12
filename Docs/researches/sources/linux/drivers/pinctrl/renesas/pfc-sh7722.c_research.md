# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh7722.c

## Purpose

`pfc-sh7722.c` is the SH7722-specific pin function controller description for the Renesas SuperH PFC framework. It does not implement runtime algorithms; instead it declares the static pin, function, mux, direction, and data-register tables consumed by the shared `sh_pfc` code.

The file maps SH7722 package pins named by port groups `PTA` through `PTZ` to GPIO data entries and alternate peripheral functions. Covered peripheral groups include SCIF0-2, SIO/SIOF, CEU/VIO, LCDC, BSC/SBSC, IRQ, SDHI, SIU, audio, DMAC, VOU, CPG status pins, SIM, TSIF, IrDA, TPU, FLCTL, and KEYSC.

## Important APIs/Data Structures

- The top-level anonymous `enum` partitions pinmux identifiers into `PINMUX_DATA`, `PINMUX_INPUT`, `PINMUX_OUTPUT`, `PINMUX_MARK`, and `PINMUX_FUNCTION` ranges. The range markers are later exported through `sh7722_pinmux_info`.
- `static const u16 pinmux_data[]` binds each GPIO data token or function mark to the configuration tokens required to realize it. Simple GPIOs use entries such as `PINMUX_DATA(PTA7_DATA, PTA7_IN, PTA7_OUT)`, while alternate functions combine marks with selector bits and port function choices.
- `static const struct sh_pfc_pin pinmux_pins[]` enumerates real GPIO pins with `PINMUX_GPIO(...)`. SH7722 has sparse ports; examples include missing `PTC6/PTC1`, `PTE3/PTE2`, `PTJ4-2`, and `PTZ7/PTZ6/PTZ0` from the exposed pin list.
- `PINMUX_FN_BASE` is defined as `ARRAY_SIZE(pinmux_pins)` so function GPIO numbering follows the concrete GPIO pin range.
- `static const struct pinmux_func pinmux_func_gpios[]` exposes alternate functions through `GPIO_FN(...)`.
- `static const struct pinmux_cfg_reg pinmux_config_regs[]` describes the 16-bit port control and selector registers, including `PACR` through `PZCR`, selector registers `PSELA` through `PSELE`, high-impedance controls `HIZCRA` through `HIZCRC`, and `MSELCRB`.
- `static const struct pinmux_data_reg pinmux_data_regs[]` maps 8-bit port data registers `PADR` through `PZDR`.
- `const struct sh_pfc_soc_info sh7722_pinmux_info` is the integration object exported to the common PFC driver.

## Control Flow

There is no executable control flow beyond static initialization. At build time the C initializers produce arrays of tokens and register descriptors. At runtime, the shared PFC core receives `sh7722_pinmux_info`, validates requested GPIO or function IDs against the enum ranges, looks up entries in `pinmux_data`, and writes the register fields described in `pinmux_config_regs` and `pinmux_data_regs`.

Selection-heavy paths require multiple table entries. For example, a function mark can depend on a port function setting plus one or more `PSEL*`, `HIZCR*`, or `MSELCRB` selector values. GPIO input/output selection is represented directly by the relevant `PT*_IN` or `PT*_OUT` tokens listed in each port control register.

## Dependencies

- Includes `<linux/kernel.h>` for `ARRAY_SIZE` and kernel types/macros.
- Includes `<cpu/sh7722.h>` for SH7722 platform declarations used by the broader SuperH build.
- Includes `"sh_pfc.h"` for `PINMUX_DATA`, `PINMUX_GPIO`, `GPIO_FN`, `PINMUX_CFG_REG`, `PINMUX_CFG_REG_VAR`, `PINMUX_DATA_REG`, `GROUP`, and the PFC structure definitions.
- Depends on the common Renesas/SuperH PFC core to interpret `struct sh_pfc_soc_info`; this file only supplies SoC-specific data.

## Integration Points

- `sh7722_pinmux_info.name` is `"sh7722_pfc"`, which identifies this SoC table to the common PFC registration path.
- `.input`, `.output`, and `.function` expose the enum ranges that the core uses to classify tokens.
- `.pins` and `.nr_pins` expose the concrete GPIO pins; `.func_gpios` and `.nr_func_gpios` expose named alternate functions.
- `.cfg_regs` and `.data_regs` point the core at MMIO register descriptions in the `0xa4050100` region for configuration and data access.
- `.pinmux_data` provides the dependency graph from a requested GPIO/function to the lower-level register field tokens needed to configure it.

## Risks

- The table is dense and positional. A wrong enum order, missing token, or mismatched `GROUP(...)` field ordering can silently route a function to the wrong register bit pattern.
- Sparse ports require explicit zero placeholders in data and config registers. Dropping a zero or using a non-variable register macro where reserved bits exist would shift later fields.
- SH7722 uses selector and high-impedance gates (`PSEL*`, `HIZCR*`, `MSELCRB`) in addition to port control fields. Missing one dependency in `pinmux_data` can make a function appear registered while the pad remains disconnected or assigned to a different block.
- Several pins support only input or only output. Incorrectly adding both directions would expose invalid GPIO behavior to clients.

## Test/Build Signals

- The main build signal is successful compilation of this file with the SuperH/Renesas PFC headers, because token mismatches usually produce compile-time errors.
- Runtime confidence comes from PFC registration accepting `sh7722_pinmux_info` and from board-level consumers successfully requesting the listed GPIOs/functions.
- Useful focused checks are table consistency checks in the shared PFC core, especially that every `GPIO_FN(...)` mark has a corresponding `PINMUX_DATA(...)` path and every nonzero register token is in the correct enum range.
- Hardware-level validation should exercise representative GPIO input/output pins and selector-heavy functions such as LCDC, CEU/VIO, SDHI, and KEYSC, where mux and high-impedance dependencies are easy to misconfigure.
