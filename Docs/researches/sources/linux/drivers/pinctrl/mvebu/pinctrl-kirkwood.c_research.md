# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-kirkwood.c

## Purpose

This file describes pin multiplexing for Marvell Kirkwood and related 98DX SoCs using the MVEBU core. It supports multiple chip variants from a single MPP mode table by masking each setting with a compact variant bitset.

## Important APIs/data structures

- Macro `V(f6180, f6190, f6192, f6281, f6282, dx4122, dx1135)` builds per-setting variant masks.
- `enum kirkwood_variant` names the supported variant masks.
- `mv88f6xxx_mpp_modes[]` is the shared MPP table with GPIO, GPO, NAND, SPI, UART, SATA, TWSI, SDIO, audio, TDM, LCD, GE, and PTP functions.
- Variant-specific control arrays define supported MPP ranges: 0-44 for 88F6180, 0-35 for 88F619x, and 0-49 for 88F628x/98DX variants.
- Variant-specific GPIO range arrays describe holes and bank boundaries.
- `mv88f6180_info`, `mv88f6190_info`, `mv88f6192_info`, `mv88f6281_info`, `mv88f6282_info`, `mv98dx4122_info`, and `mv98dx1135_info` are complete `mvebu_pinctrl_soc_info` instances.

## Control flow

The platform match table returns a pointer to a prebuilt SoC info structure. `kirkwood_pinctrl_probe()` stores that pointer in platform data and calls `mvebu_pinctrl_simple_mmio_probe()`. The shared helper maps the MMIO resource, creates control data, and invokes the MVEBU core. During core setup, each mode's settings are filtered by the SoC info variant mask, so only functions valid on the matched chip become visible.

## Dependencies

This file depends on platform/OF/property APIs, direct MMIO, and `pinctrl-mvebu.h`. It includes clk headers but does not actively manage a clock. Runtime operation needs one memory resource for the MPP register block.

## Integration points

DT compatible strings such as `marvell,88f6281-pinctrl` select the appropriate SoC info. Consumer pin states use the MVEBU core's `marvell,function` and `marvell,pins`. GPIO integration uses variant-specific `mvebu-gpio` ranges, which represent the valid GPIO subset for each chip.

## Risks

The variant mask table is large and contains repeated mux values with different names or availability masks, so transcription mistakes can produce hard-to-see mux exposure bugs. Some modes have `gpo` rather than bidirectional `gpio`, which affects GPIO direction support in the MVEBU core. The probe uses static SoC info structures, so the control-data pointer is overwritten during probe and is not designed for multiple independent instances of the same compatible.

## Test/build signals

Build signals include successful expansion of the dense `MPP_VAR_FUNCTION()` table and MMIO helper references. Runtime signals include correct group counts per variant, expected absence of higher MPPs on smaller variants, correct GPIO/GPO direction acceptance, successful GPIO range registration, and working mux selections for common boot-time functions such as NAND, SPI, UART, SATA, and TWSI.
