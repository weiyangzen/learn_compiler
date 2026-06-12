# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-mxs.h

## Purpose
This header defines the shared MXS pinctrl ABI between the common implementation in `pinctrl-mxs.c` and MXS SoC-specific pin table files. It centralizes pin ID encoding, device tree pinmux/config bit decoding, register-offset descriptions, and the common probe declaration.

## Important APIs/Data Structures
`MXS_PINCTRL_PIN()` creates a `PINCTRL_PIN()` descriptor from a numeric pin macro. `PINID(bank, pin)`, `MUXID_TO_PINID()`, `MUXID_TO_MUXSEL()`, `PINID_TO_BANK()`, and `PINID_TO_PIN()` encode and decode MXS pin identifiers. Pin config bits use presence flags `PULL_PRESENT`, `VOL_PRESENT`, and `MA_PRESENT` plus extraction macros. The main structures are `struct mxs_function`, `struct mxs_group`, `struct mxs_regs`, and `struct mxs_pinctrl_soc_data`. The exported common entry point is `mxs_pinctrl_probe()`.

## Control Flow
There is no executable control flow in this header. It shapes how SoC files describe pins and how `pinctrl-mxs.c` decodes device tree data into bank, pin, mux selector, and optional electrical configuration fields.

## Dependencies
The header depends on platform-device and pinctrl descriptor types. It is included by both the common MXS implementation and SoC-specific MXS pinctrl files.

## Integration Points
Device tree `fsl,pinmux-ids` values are interpreted according to the header's mux ID layout: bank bits 15..12, pin bits 11..4, and mux selector bits 3..0. Optional config values are packed with presence bits so the common driver can distinguish omitted properties from explicit zero values.

## Risks
The packed bit layouts are contract-sensitive. If DTS bindings, SoC tables, or the common driver disagree on these fields, pins can be assigned to the wrong bank or configured with unintended pull/voltage/drive settings. `struct mxs_group.config` is a `u8`, so future expansions beyond the current packed format would need structure changes.

## Test/Build Signals
Build signals are type compatibility between SoC files and `pinctrl-mxs.c`. Runtime validation comes indirectly from correctly parsed `fsl,pinmux-ids`, correct group counts, and expected register writes during mux/config state selection.
