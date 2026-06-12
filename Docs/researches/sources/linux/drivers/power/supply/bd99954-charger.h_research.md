# Research: sources/linux/drivers/power/supply/bd99954-charger.h

## Purpose

This header defines the register, bitfield, status, interrupt, chip-id, and temperature-state contract used by the BD99954 charger driver. It is not a standalone driver; it is the authoritative local map that lets `bd99954-charger.c` allocate `regmap_field` objects and refer to hardware fields symbolically instead of repeating raw register addresses and bit positions.

## Important APIs and Data Structures

- Public constants include `BD9995X_MANUFACTURER`, `BD9995X_IRQ_PIN`, chip IDs for BD99954/BD99955/BD99956, and the `BD9995X_VSYS_PRECHARGE_OFFSET_MV` value.
- Register address macros cover standard charger commands, extended charger status/configuration commands, measurement registers, interrupt set/status registers, OTP/debug registers, and system-control registers.
- `enum bd9995x_fields` assigns stable indexes to every regmap field used by the driver. The final `F_MAX_FIELDS` value is the array size contract for `struct bd9995x_device::rmap_fields`.
- `bd9995x_reg_fields[]` maps each enum value to a concrete `REG_FIELD(register, lsb, msb)` descriptor.
- Charging state macros such as `CHGSTM_TRICKLE_CHARGE`, `CHGSTM_FAST_CHARGE`, `CHGSTM_DONE`, and error states drive charge status and charge-type reporting.
- `STATUS_*`, `INT*_ALL`, reset bits, and `F_BATTEMP` temperature codes define status interpretation and IRQ mask initialization.

## Control Flow

The header has no runtime control flow, but it controls how the C file builds runtime behavior. During probe, `bd99954-charger.c` iterates over `bd9995x_reg_fields[]` and allocates one regmap field per enum index. Property reads use field indexes such as `F_CHGSTM_STATE`, `F_VBAT_VAL`, `F_IBATP_VAL`, and `F_BATTEMP`. Hardware initialization writes field indexes such as `F_CHG_EN`, `F_VSYSREG_SET`, `F_ICHG_SET`, and interrupt mask fields. The interrupt handler uses `F_INT0_SET` through `F_INT7_SET` and status register macros to mask, acknowledge, and unmask IRQ groups.

## Dependencies

The header depends on `<linux/regmap.h>` for `struct reg_field` and `REG_FIELD()`. It also assumes Linux bit macros are available through included kernel headers in the C file. The register map is designed for the regmap range-window configuration in `bd99954-charger.c`; many extended addresses exceed the base 8-bit I2C register window and rely on `MAP_SET` window selection.

## Integration Points

The primary integration point is the local inclusion from `bd99954-charger.c`. Field enum order, array indexes, and `F_MAX_FIELDS` must remain synchronized because the C file allocates and stores fields by index. Status macros are consumed by power-supply property translation, while interrupt masks are consumed by hardware initialization and IRQ handling. Chip-id constants gate probe support, and the battery-temperature codes map hardware states to power-supply health.

## Risks

Because the field table is index-addressed, inserting enum values without matching `bd9995x_reg_fields[]` entries can silently corrupt field allocation and later register accesses. Some field definitions appear easy to confuse because VBUS and VCC USB charger detection blocks are similar and share many names. The header defines chip IDs beyond the one accepted by the C file, so presence of constants should not be mistaken for tested support. Interrupt masks are broad; adding or removing bits changes which substatus registers the handler will clear and may affect event visibility.

## Test and Build Signals

The main build signal is successful compilation of `bd99954-charger.c` with all `F_*` indexes resolved and `F_MAX_FIELDS` matching the allocated field array. Static review should check enum/table alignment, valid register-window coverage for every register address, and correct bit ranges for multi-bit fields. Runtime validation comes indirectly through successful regmap-field allocation, chip-id reads, property reads from expected fields, hardware initialization writes to expected selectors, and IRQ acknowledgement using the `INT*_ALL` masks.
