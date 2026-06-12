# Research: sources/linux/drivers/regulator/da9121-regulator.h

## Purpose

`da9121-regulator.h` is the private register and bitfield definition header for the DA9121 regulator family driver. It centralizes variant IDs, polling constants, register addresses, event/status/mask bits, buck control masks, OTP identity constants, and VRC/MRC values used by `da9121-regulator.c`.

## Important APIs and Data Structures

- `enum da9121_variant` defines the logical descriptor/current-range families used by the C driver.
- `enum da9121_subvariant` defines concrete product IDs selected by I2C/OF match data.
- `DA9121_DEFAULT/MAX/MIN_POLLING_PERIOD_MS` bound the passive IRQ polling interval.
- Register address macros cover system status/event/mask/config, GPIO, buck channel, and OTP registers.
- Status, event, and mask macros define corresponding bits for temperature, power-good, over/under-voltage, over-current, GPIO, and shutdown-good events.
- Buck masks define enable, slew, current limit, mode, voltage select, VOUT, and ripple-cancel fields.
- OTP constants define allowed device IDs and expected MRC/VRC values for DA9121, DA913x, DA9220, DA9217, and DA914x parts.

## Control Flow

This header has no executable control flow. Its macros drive the C driver's model selection, regmap access tables, current and mode field updates, IRQ event matching, and device identity validation.

## Dependencies

- Includes `dt-bindings/regulator/dlg,da9121-regulator.h` for mode and ripple-cancel values shared with device tree bindings.
- Requires normal Linux bit macros such as `BIT()` from the includer context.
- Used directly by `da9121-regulator.c`; it is not a broad public UAPI header.

## Integration Points

- Provides the symbolic names used by `status_event_handling[]` for event-to-notifier mapping.
- Provides register ranges for one-channel and two-channel regmap access tables.
- Provides OTP constants for `da9121_check_device_type()`.
- Provides buck control masks used by regulator descriptors and current/mode helpers.

## Risks

- Macro naming distinguishes `DA9121_*` and `DA9xxx_*` fields; using the wrong prefix can target channel-1-only versus dual-channel bits incorrectly.
- Variant and subvariant enum order must stay aligned with C driver match data and descriptor tables.
- OTP VRC/MRC constants are hard validation gates; datasheet revisions or new variants require careful updates.
- Register masks are raw unshifted values in several paths, so callers must shift values explicitly when fields are not at bit 0.

## Test and Build Signals

- Compile validation catches most missing macro or enum references from `da9121-regulator.c`.
- Runtime identity tests should read OTP registers and compare against the constants in this header.
- IRQ tests should verify each status/event/mask triplet maps to the expected register bank and bit.
