# Research: sources/linux/drivers/leds/flash/leds-mt6370-flash.c

## Purpose
This platform driver supports the MediaTek MT6370 PMIC flashlight block. It exposes one or two hardware flash channels, including a joint-output mode when both channels are listed in one logical LED.

## Important APIs/Data Structures
- `struct mt6370_priv` stores the parent regmap, mutex, active channel bitmap, LED count, and LED array.
- `struct mt6370_led` stores LED number, parent pointer, flash class device, and V4L2 flash handle.
- Flash callbacks include `mt6370_flash_brightness_set`, `mt6370_strobe_set`, `mt6370_strobe_get`, `mt6370_timeout_set`, and `mt6370_fault_get`.
- `mt6370_init_flash_properties` parses `led-sources` and current/timeout properties and configures LED flash settings.
- `mt6370_clamp` aligns requested values to device min/max/step.

## Control Flow
Probe validates child count, allocates private state, gets the parent regmap, then iterates child nodes. For each child, it parses `led-sources`, rejects invalid or duplicate channels, assigns single-channel or joint LED number, clamps torch/flash current limits, programs minimum flash brightness while off, initializes timeout settings, registers the LED flash class device, and creates a V4L2 flash subdevice with devm cleanup.

## Dependencies
The driver depends on `MFD_MT6370`, LED class/flash class, parent regmap, OF child nodes, mutexes, and optional V4L2 flash LED class. Kconfig applies the V4L2 compatibility guard.

## Integration Points
The OF compatible is `mediatek,mt6370-flashlight`. Child nodes use `led-sources`, `led-max-microamp`, `flash-max-microamp`, and `flash-max-timeout-us`. A `led-sources` array with both channels enables joint flash output mode and raises maximum torch/strobe limits.

## Risks
Duplicate or out-of-range channels fail probe. Joint mode changes current limits and register update behavior. The driver preloads minimum flash current to avoid spikes; removing that behavior would be risky. V4L2 registration is tied to devm actions, so cleanup ordering matters if registration changes.

## Test/Build Signals
Build with `CONFIG_LEDS_MT6370_FLASH`. Runtime signals include valid parent regmap discovery, LED flash class devices matching child nodes, joint mode when two sources are specified, V4L2 flash subdevices when enabled, strobe state reads from `MT6370_REG_FLEDEN`, and fault mapping from `FLEDSTAT1`/charge status bits.
