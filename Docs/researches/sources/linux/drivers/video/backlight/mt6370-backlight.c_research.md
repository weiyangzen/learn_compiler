# Research: sources/linux/drivers/video/backlight/mt6370-backlight.c

## Purpose
`mt6370-backlight.c` drives MediaTek/Richtek MT6370-family backlight hardware. It supports common 11-bit brightness devices and MT6372 14-bit brightness devices with vendor-specific protection/PWM properties.

## Important APIs/Data Structures
`struct mt6370_priv` stores device, regmap, optional enable GPIO, backlight handle, vendor ID, brightness masks/shifts, and default max brightness. `mt6370_bl_ops` implements update/get. Register and bitfield constants define enable, channel, PWM, boost, over-voltage, over-current, and brightness fields.

## Control Flow
Probe gets the parent regmap, optional enable GPIO, validates hardware vendor info against compatible data, initializes backlight properties from firmware, registers the backlight, and applies default brightness. Updates write brightness across the appropriate register field and toggle enable/GPIO based on nonzero brightness. Get reads and decodes the current brightness field.

## Dependencies
It depends on platform devices, parent regmap, GPIO descriptors, firmware properties, OF match data, bitfield helpers, and the backlight core.

## Integration Points
Device-tree compatible strings select MT6370/common or MT6372 behavior. Firmware must provide `mediatek,bled-channel-use`; optional properties tune PWM hysteresis, OVP/OCP, and exponential mode.

## Risks
Probe rejects mismatched compatible strings by reading vendor info, so incorrect DT prevents binding. Brightness width differs across variants, making mask/shift selection critical. Required channel-use property can fail probe.

## Test/Build Signals
Build requires regmap, GPIO, OF/device-property, and backlight support. Runtime signals include vendor-info validation, successful property-to-register programming, correct max brightness, and decoded get-brightness matching writes.
