# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/leds.h

## Purpose
`leds.h` declares the b43legacy LED support interface and provides empty stubs when LED support is disabled.

## Important APIs and Data Structures
- `struct b43legacy_led` stores the owning device, LED class device, GPIO index, active-low flag, and unique LED name.
- `B43legacy_LED_BEHAVIOUR` and `B43legacy_LED_ACTIVELOW` parse SPROM LED descriptor bytes.
- `enum b43legacy_led_behaviour` lists fixed, activity, radio, transfer, association, weird, and inactive modes.
- Public APIs are `b43legacy_leds_init()` and `b43legacy_leds_exit()`.

## Control Flow
When `CONFIG_B43LEGACY_LEDS` is enabled, the real struct and function prototypes are visible. When disabled, `struct b43legacy_led` is empty and init/exit are inline no-ops so `struct b43legacy_wldev` can still embed LED fields.

## Dependencies
Enabled builds depend on Linux types and LED class headers. The declarations use `struct b43legacy_wldev` from the b43legacy core.

## Integration Points
`b43legacy.h` includes this header to place LED objects in each wireless device. `main.c` calls the init/exit APIs without needing feature guards. `leds.c` implements the enabled path.

## Risks
Changing the enum values can break SPROM behavior decoding. The empty struct path changes memory layout compared to LED-enabled builds, so code must not inspect LED fields without the feature enabled. Name length must remain compatible with generated LED names.

## Test/Build Signals
Build with LED support enabled and disabled. Enabled builds should link `leds.o`; disabled builds should compile all call sites against stubs. Runtime LED tests are only applicable when the LED class feature is selected.
