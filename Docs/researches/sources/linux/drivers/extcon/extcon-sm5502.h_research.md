# Research: sources/linux/drivers/extcon/extcon-sm5502.h

## Purpose
This header defines the SM5502/SM5504 MUIC register map, masks, switch encodings, timing constants, device-type fields, and interrupt enums consumed by the SM5502 extcon driver.

## Important APIs/Data Structures
- `enum sm5502_reg` enumerates register addresses from device ID through reserved IDs and `SM5502_REG_END`.
- Control, interrupt-mask, ADC, timing, device-type, manual-switch, and reset macros define bit positions and masks for SM5502 and SM5504 variants.
- `DM_DP_SWITCH_*` and `VBUSIN_SWITCH_*` macros encode manual switching of USB data pins, audio/UART paths, and VBUS routing.
- `enum sm5502_irq` and `enum sm5504_irq` define logical interrupt IDs for the two chip layouts.
- `SM5502_IRQ_*_MASK` and `SM5504_IRQ_*_MASK` provide bit masks used by regmap IRQ tables.

## Control Flow
The header has no runtime control flow. It provides constants used by `extcon-sm5502.c` for regmap bounds, volatile register selection, chip initialization tables, ADC/device-type decoding, manual path programming, and nested IRQ registration.

## Dependencies
- Uses the kernel `BIT()` macro for interrupt masks.
- Intended for inclusion by kernel driver code that already has Linux integer and bit macro definitions available.

## Integration Points
- Included directly by `sources/linux/drivers/extcon/extcon-sm5502.c`.
- The register and interrupt definitions must match the SM5502 and SM5504 regmap IRQ chips in the C file.
- Manual switch macros feed `sm5502_muic_set_path()`.
- Device-type masks feed `sm5502_muic_get_cable_type()` through per-chip `otg_dev_type1` match data.

## Risks
- `SM5502_REG_DEV_TYPE1_AUDIO_TYPE1__MASK` appears to be a duplicate/misnamed macro for the audio type 2 shift, which can confuse future changes.
- Some switch macros lack spacing around shifts but compile as intended; maintenance edits should preserve precedence.
- The header mixes SM5502 and SM5504 definitions in one namespace, so using the wrong variant's mask can silently program the wrong bits.
- IRQ enum order must remain synchronized with the C file's `sm5502_irqs[]`, `sm5504_irqs[]`, and named IRQ arrays.

## Test/Build Signals
- Build validation comes from compiling `extcon-sm5502.c` against this header.
- Static review should compare register offsets, bit masks, and IRQ ordering against both SM5502 and SM5504 datasheets.
- Runtime validation of USB, OTG, charger, and attach/detach interrupts indirectly verifies the constants here.
