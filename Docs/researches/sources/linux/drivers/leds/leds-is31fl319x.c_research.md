# Research: sources/linux/drivers/leds/leds-is31fl319x.c

## Purpose
`leds-is31fl319x.c` supports ISSI/SI-EN IS31FL3190/3191/3193/3196/3199 and SN319x I2C light-effect LED controllers.

## Important APIs/Data Structures
`struct is31fl319x_chipdef` captures per-chip LED count, reset register, regmap config, brightness callback, current limits, and 3196/3199-family flag. `struct is31fl319x_chip` owns I2C client, optional shutdown GPIO, regmap cache, mutex, audio gain, and up to nine `struct is31fl319x_led` entries. The regmap is write-only with cached defaults because reading hardware registers is documented as unsafe.

## Control Flow
Probe checks I2C functionality, initializes the mutex, parses firmware children and current limits, toggles optional shutdown GPIO, initializes regmap, writes reset to verify the chip responds, computes a safe aggregate current limit, programs current/audio settings, then registers configured LEDs. Brightness writes update the channel PWM register, read cached PWM values for all channels to determine which outputs should be enabled, issue a data update, and toggle chip shutdown depending on whether any LED remains on.

## Dependencies
The driver depends on I2C, regmap cache, firmware child nodes, optional GPIOs, LED class APIs, and Device Tree compatible match data.

## Integration Points
It binds to `issi,is31fl319*` and `si-en,sn319*` compatibles. Child nodes use one-based `reg`, optional `label`, `linux,default-trigger`, and `led-max-microamp`; the parent can provide `audio-gain-db` for 3196/3199. The object is built from `CONFIG_LEDS_IS31FL319X`.

## Risks
Because hardware reads are unavailable, correctness relies on regmap cache state. Per-LED current properties are collapsed to the minimum current because the chip only supports a global limit. Child duplicate or out-of-range `reg` values fail probe. The 3190 current conversion accepts only discrete current values and warns/falls back for unsupported values.

## Test/Build Signals
Build signal: `CONFIG_LEDS_IS31FL319X` maps to `leds-is31fl319x.o`. Tests should cover each chipdef, duplicate/out-of-range child regs, global current aggregation, shutdown GPIO toggling, and brightness transitions that enable/disable the chip.
