# Research: sources/linux/drivers/leds/flash/leds-mt6360.c

## Purpose
This platform driver supports the MediaTek/Richtek MT6360 PMIC LED block. It handles RGB/current-sink LEDs, a virtual multicolor LED, moonlight/indicator current sink, and two flash LED channels with torch and strobe support.

## Important APIs/Data Structures
- `struct mt6360_priv` stores parent regmap, lock, active LED bitmap, count, device pointer, and flexible array of `struct mt6360_led`.
- `struct mt6360_led` stores LED number, parent pointer, default state, normal LED class device, multicolor class device, flash class device, and V4L2 handle.
- Brightness callbacks include `mt6360_mc_brightness_set`, `mt6360_isnk_brightness_set`, and `mt6360_torch_brightness_set`.
- Flash callbacks include `mt6360_flash_brightness_set`, `mt6360_strobe_set`, `mt6360_strobe_get`, `mt6360_timeout_set`, and `mt6360_fault_get`.
- Property initializers split normal current-sink setup from flash LED setup.

## Control Flow
Probe counts child nodes, allocates controller state sized to the number of LEDs, gets the parent regmap, then iterates children. Each child must provide a `color`; RGB or multicolor children become a virtual multicolor LED with nested channel nodes, while other nodes read `reg`. The driver prevents duplicate channel use through `leds_active`, initializes current or flash properties, applies default state, registers the appropriate LED class device, and optionally creates V4L2 flash subdevices. Remove releases V4L2 flash handles.

## Dependencies
The driver depends on `MFD_MT6360`, OF, LED class, LED flash class, LED multicolor class, parent regmap access, and optional V4L2 flash LED class. Kconfig explicitly requires `LEDS_CLASS_FLASH` and `LEDS_CLASS_MULTICOLOR`.

## Integration Points
The OF compatible is `mediatek,mt6360-led`. Child nodes use `color`, `reg`, current properties such as `led-max-microamp`, flash properties `flash-max-microamp` and `flash-max-timeout-us`, and common LED defaults/triggers. It integrates current-sink channels with the multicolor LED class and flash channels with the LED flash and V4L2 flash classes.

## Risks
The active-channel bitmap is central: duplicate `reg` values or multicolor subchannels fail probe. Default-state initialization may write hardware before userspace sees the LED. Flash brightness is preconfigured to minimum while off to avoid current spikes, so later changes must preserve that safety behavior. Mixed RGB, moonlight, and flash child handling makes binding mistakes easy.

## Test/Build Signals
Build with `CONFIG_LEDS_MT6360` and all required class symbols. Runtime signals include child-count validation, parent regmap discovery, successful registration of normal/multicolor/flash LED class devices, V4L2 subdevices for flash channels when enabled, and fault reporting from charge/flash status registers.
