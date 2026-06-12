# Research: sources/linux/drivers/leds/leds-max77705.c

## Purpose
This file implements RGB LED support for the Maxim MAX77705 PMIC. It supports both single-color LED class devices and multicolor RGB LED class devices, including hardware blink period encoding.

## Important APIs/Data Structures
`struct max77705_led` holds a normal LED classdev, a multicolor classdev, a regmap, and sub-LED descriptors. `max77705_led_brightness_set()` writes channel brightness registers and updates the LED enable register per channel. `max77705_rgb_blink()` maps requested on/off delays into MAX77705 blink register fields. `max77705_parse_subled()` and `max77705_add_led()` parse fwnode children and register single or multicolor LEDs.

## Control Flow
Probe builds a regmap over the parent I2C client with an RGBLED register base and then iterates platform-device children. Each child is interpreted as either RGB when its `color` is `LED_COLOR_ID_RGB`, or as a single LED otherwise. RGB nodes allocate one `mc_subled` per child subnode and register a multicolor class device; single nodes allocate one subled and register a normal LED class device. Both paths initialize hardware to off after registration.

## Dependencies
The driver depends on MAX77705 private MFD definitions for RGBLED registers and delay constants, I2C regmap, LED multicolor class APIs, platform devices, fwnode/OF child parsing, and DT LED color IDs.

## Integration Points
It is a platform child of a MAX77705 I2C MFD device and initializes its own regmap over the parent I2C client. Device-tree child nodes describe either logical RGB LEDs with subnodes or single LEDs. User space interacts through regular LED class devices or multicolor LED class devices with blink support.

## Risks
`max77705_parse_subled()` rejects `reg == 0`, so channel zero appears unusable despite `MAX77705_LED_REG_BRIGHTNESS(0)` existing; this should be checked against binding expectations. The helper passes the enable mask and value arguments to `regmap_update_bits()` in reversed order in brightness updates, which is a high-risk behavior bug if not intentional. Blink delay quantization is complex and has branch thresholds that should be tested against hardware timing tables. RGB parent `reg` is validated but not used to select channels beyond the subnodes.

## Test/Build Signals
Build signals include successful compilation with multicolor LED and MAX77705 private headers. Runtime signals include successful platform probe, correct parsing of RGB/single children, LED enable register changes on brightness writes, multicolor component calculations, and blink register writes for requested delays.
