# Research: sources/linux/drivers/leds/leds-tps6105x.c

## Purpose
This platform child driver exposes the TPS6105x torch-mode LED current control as an LED class device.

## Important APIs/Data Structures
`struct tps6105x_priv` stores the parent regmap, class device, and optional firmware child node. The driver relies on parent `struct tps6105x` platform data and register definitions from `linux/mfd/tps6105x.h`.

## Control Flow
`tps6105x_led_probe()` obtains parent platform data, exits unless the chip is configured for torch mode, allocates state, gets an optional child fwnode from the parent, configures the chip mode and torch current bits, and registers the LED with max brightness 7. Brightness writes update `TPS6105X_REG0_TORCHC_MASK` with the requested level shifted into place.

## Dependencies
The file depends on the TPS6105x MFD parent, regmap, platform bus, LED class, and optional firmware child node handling.

## Integration Points
The LED appears as a child platform device named `tps6105x-leds`. LED naming uses `devicename = "tps6105x"` and default label `:torch`, optionally refined by the child firmware node.

## Risks
Probe depends on legacy platform data and rejects non-torch parent modes. The fwnode is manually put via a devm action. Brightness values are trusted to fit the 3-bit field through LED max brightness.

## Test/Build Signals
Build with the TPS6105x MFD and regmap APIs. Runtime tests should verify non-torch rejection, torch mode register programming, brightness values 0 through 7, and optional fwnode naming.
