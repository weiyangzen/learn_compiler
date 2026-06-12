# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8196.h

## Purpose

This header provides MT8196 pin and interrupt metadata for the MediaTek Paris pinctrl implementation. It defines a 293-entry `mtk_pins_mt8196[]` table and a matching `eint_pins_mt8196[]` debounce/instance table, covering GPIO mux alternatives, EINT routing, and drive group selection for a newer MediaTek SoC.

## Important APIs/Data Structures

- `EINT_INVALID_BASE`: sentinel value `0xff` used in the EINT pin table for pins without a valid EINT instance.
- `mtk_pins_mt8196[]`: `struct mtk_pin_desc` array built with Paris `MTK_PIN` descriptors.
- `eint_pins_mt8196[]`: `struct mtk_eint_pin` array built with `MTK_EINT_PIN`, mapping pin numbers to EINT controller instances, indices, and debounce capability flags.
- `MTK_FUNCTION(...)`: mux value/name entries for GPIO, display, audio, modem, PCIe, GPS, SCP, SPI, I2C, debug monitor, storage, and other SoC functions.
- `DRV_GRP4` and related drive identifiers: per-pin drive handling selectors consumed by common MediaTek pinconf code.

## Control Flow

The header is declarative. Runtime control starts in the MT8196 platform driver that includes this table in SoC data. Paris probe registers pinctrl and GPIO state from `mtk_pins_mt8196[]`; EINT setup uses the separate `eint_pins_mt8196[]` array when building interrupt support. Later mux requests validate the requested function against the per-pin `.funcs` list, and GPIO-to-IRQ resolves through the EINT metadata.

## Dependencies

- Includes `pinctrl-paris.h` for `MTK_PIN`, `MTK_EINT_PIN`, `MTK_EINT_FUNCTION`, and `MTK_FUNCTION`.
- Depends on `mtk-eint` structures via Paris headers.
- Requires companion MT8196 SoC data to supply register base names, register ranges, bias/drive helper callbacks, and EINT controller configuration.

## Integration Points

- Consumed by the MT8196 pinctrl platform driver as SoC-specific data.
- Exposed to board DTS files through `pinmux` numeric encodings and EINT-capable GPIO IRQs.
- The `eint_pins_mt8196[]` table feeds debounce and controller-instance routing used by `mtk_build_eint()` and later `gpio_to_irq`/debounce paths.

## Risks

- MT8196 has many pins and a distinct EINT table; mismatches between `mtk_pins_mt8196[]` EINT numbers and `eint_pins_mt8196[]` instances can produce interrupt-only failures.
- `EINT_INVALID_BASE` marks non-EINT pins; accidentally treating those as valid can route to nonexistent interrupt hardware.
- Generated table edits are high risk because nearby pins often differ only by mux number or suffix.
- The header does not contain register offsets, so successful compilation does not prove the register tables agree with the descriptor data.

## Test/Build Signals

- Compile the MT8196 pinctrl driver and `pinctrl-paris.c` with `CONFIG_PINCTRL_MEDIATEK` coverage.
- Boot-time signals include no Paris probe errors, successful EINT setup or only expected warnings, and `gpiochip` registration with 293 GPIOs.
- DTS validation should exercise representative pin states and GPIO IRQ/debounce paths, especially pins marked with invalid EINT bases.
