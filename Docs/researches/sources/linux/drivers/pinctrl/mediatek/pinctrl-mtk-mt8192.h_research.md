# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8192.h

## Purpose

This header defines the MT8192 pin descriptor table used by the MediaTek Paris pinctrl driver. It enumerates 228 pins, `GPIO0` through `GPIO227`, and records each pin's GPIO identity, EINT capability, drive group, and alternate mux functions.

## Important APIs/data structures

- `mtk_pins_mt8192[]` is a `static const struct mtk_pin_desc` array.
- Entries are created with `MTK_PIN()` and include `MTK_EINT_FUNCTION()`, a drive group, and `MTK_FUNCTION()` mux alternatives.
- Most pins use `DRV_GRP4`; six SIM-related pins, `GPIO45` through `GPIO50`, use `DRV_GRP0`.
- Several audio pins near the tail use `MTK_EINT_FUNCTION(NO_EINT_SUPPORT, NO_EINT_SUPPORT)`, explicitly marking no EINT support while still offering audio mux functions.
- The final `GPIO220` through `GPIO227` entries return to simple GPIO-only descriptors with EINT numbers 208-216, skipping EINT 213.

## Control flow

The file is a static data source. The MT8192 pinctrl driver registers `mtk_pins_mt8192[]` with the common pinctrl path, after which mux requests are resolved by looking up a pin and selecting the requested mux value/function pair. EINT-capable pins use the EINT fields for interrupt routing; pins marked with `NO_EINT_SUPPORT` are present for muxing but should not be exposed as interrupt-capable GPIOs.

## Dependencies

The header directly includes `pinctrl-paris.h`, which supplies the MediaTek Paris macros and `struct mtk_pin_desc`. It also relies on MediaTek drive constants `DRV_GRP4` and `DRV_GRP0`, and on common EINT code recognizing `NO_EINT_SUPPORT`.

## Integration points

The sole exported table, `mtk_pins_mt8192[]`, integrates with the MT8192 pinctrl driver's SoC data. Device-tree consumers depend on the exact function names for SPI, I2S, TDM, PWM, MSDC, PCIe, JTAG, SPMI, audio, modem, connectivity, and debug signals. GPIO and interrupt consumers depend on the table's EINT support markers and non-linear tail mappings.

## Risks

The presence of both `DRV_GRP4` and `DRV_GRP0` means drive-strength handling is not uniform; applying the common group to the SIM pins would be a hardware-level configuration bug. The `NO_EINT_SUPPORT` entries must be preserved so audio-only pins are not falsely exposed as interrupt-capable. The final EINT sequence is non-contiguous, so validation should not assume a direct GPIO-to-EINT arithmetic mapping.

## Test/build signals

Build validation should compile the MT8192 pinctrl driver against this header and confirm the table has 228 entries. Runtime validation should inspect pinctrl debug output for all pins, test representative mux groups including the `DRV_GRP0` SIM pins and no-EINT audio pins, confirm GPIO-only tail pins remain visible, and verify EINT requests fail or succeed according to the explicit EINT support markers.
