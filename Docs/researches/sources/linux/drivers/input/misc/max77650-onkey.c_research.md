# Research: sources/linux/drivers/input/misc/max77650-onkey.c

## Purpose
`max77650-onkey.c` is a platform child input driver for the MAX77650/MAX77651 ONKEY block. It reports ONKEY edge interrupts as a configured key or switch event.

## Important APIs/Data Structures
`struct max77650_onkey` contains the input device and selected Linux code. The driver uses `MAX77650_REG_CNFG_GLBL` through the parent regmap and mode bits `MAX77650_ONKEY_MODE_PUSH` or `MAX77650_ONKEY_MODE_SLIDE`.

## Control Flow
Probe gets the parent regmap, reads optional `linux,code`, selects pushbutton `EV_KEY` mode or slide `EV_SW` mode based on `maxim,onkey-slide`, updates the global configuration register, fetches falling and rising IRQs named `nEN_F` and `nEN_R`, allocates input, requests both IRQs, and registers input. The falling handler reports value 0 and the rising handler reports value 1 for the configured code.

## Dependencies
The driver depends on the MAX77650 MFD parent, regmap, platform IRQ resources, device properties, and the input subsystem. It matches `maxim,max77650-onkey` and has a platform alias.

## Integration Points
Board descriptions supply `linux,code`, optional slide-mode property, and named IRQ resources. Input integration is minimal: one configured key or switch code.

## Risks
Edge naming and semantic mapping are easy to invert if the MFD IRQ names do not match hardware polarity. The code defaults to `KEY_POWER`, but slide mode changes event type to `EV_SW` while keeping the same numeric code unless overridden. Probe programs hardware mode before IRQ and input registration, so partial probe failures can leave the mode changed.

## Test/Build Signals
Build signals include MAX77650 MFD, regmap, input, and platform IRQ support. Runtime checks should cover push and slide modes, custom `linux,code`, both edge IRQs, correct press/release polarity, and successful global configuration register updates.
