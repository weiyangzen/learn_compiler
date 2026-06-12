# Research: sources/linux/drivers/extcon/extcon-rt8973a.h

## Purpose
This header is the register and bitfield contract for the RT8973A MUIC extcon driver. It defines the I2C register map, masks, shift values, switch encodings, reset values, and logical interrupt numbers used by `extcon-rt8973a.c`.

## Important APIs/Data Structures
- `enum rt8973a_types` currently identifies the supported chip type, `TYPE_RT8973A`.
- `enum rt8973A_reg` enumerates the RT8973A register addresses from `DEVICE_ID` through `RESET` and `RT8973A_REG_END`.
- Device ID masks split vendor and version fields.
- `RT8973A_REG_CONTROL1_*` macros define interrupt masking, auto-configuration, I2C reset, switch-open, charger-type, USB charger-detect, and ADC-enable bits.
- `RT8973A_REG_DEV1_*` and `RT8973A_REG_DEV2_*` macros decode detected OTG, SDP, UART, charger, and jig states.
- `DM_DP_SWITCH_*` macros encode manual DP/DM switch settings for open, USB, and UART routing.
- `enum rt8973a_irq` and `RT8973A_INT*_*_MASK` define the logical IRQ order expected by the regmap IRQ table.

## Control Flow
The header has no executable control flow. Its definitions feed the C driver's regmap configuration, initialization masks, manual switch writes, ADC/device-type decoding, and nested IRQ registration. The C file assumes the enum order in `enum rt8973a_irq` matches the order of `rt8973a_irqs[]` and `rt8973a_muic_irqs[]`.

## Dependencies
- Uses the kernel `BIT()` macro, so users must include a kernel bitops-capable context before or alongside this header.
- Intended for use by the RT8973A extcon driver and not as a generic exported userspace ABI.

## Integration Points
- Included directly by `sources/linux/drivers/extcon/extcon-rt8973a.c`.
- Register values map directly to RT8973A I2C/regmap accesses.
- Switch encodings are consumed by `rt8973a_muic_set_path()`.
- Interrupt enum values are consumed by the regmap IRQ chip and virq lookup logic.

## Risks
- Several interrupt-mask macro names use `RT9873A` instead of `RT8973A`; the values are still used only as macros, but the naming inconsistency can cause maintenance mistakes.
- `RT8973A_INT2_UVLOT_MASK` appears to encode bit 0 while the corresponding enum starts INT2 with UVLO after INT1 entries; any mismatch with hardware status bits would break nested IRQ decoding.
- Manual switch macros assume DP and DM fields are programmed symmetrically.
- Because the header is tightly coupled to enum order, inserting new interrupt enum values without updating the regmap IRQ table would corrupt event mapping.

## Test/Build Signals
- Build validation is primarily compiler coverage from `extcon-rt8973a.c`.
- Static checks should verify register names, masks, and enum order against the hardware datasheet and the driver's regmap IRQ table.
- Runtime tests for attach/detach, charger, jig, and protection IRQs indirectly validate these definitions.
