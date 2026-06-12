# Research: sources/linux/include/linux/leds-lp3952.h

## Purpose
`leds-lp3952.h` declares register constants and internal data structures for the TI LP3952 RGB LED controller driver.

## Important APIs/Data Structures
The header defines register addresses, command register count, brightness and label limits, enable/pattern bit masks, and LED channel masks. Timing enums `lp3952_tt` and `lp3952_cet` encode transition and command execution times. `enum lp3952_colour_I_log_0` encodes maximum current percentages. `enum lp3952_leds` names RGB1/RGB2 channels and all-channel sentinel. `struct lp3952_ctrl_hdl` embeds `struct led_classdev` per channel. `struct ptrn_gen_cmd` packs pattern generator command fields into two bytes. `struct lp3952_led_array` stores regmap, I2C client, enable GPIO, and channel controls.

## Control Flow
This file is declarative. The LP3952 driver uses constants to access registers, initializes `lp3952_led_array`, exposes each `lp3952_ctrl_hdl` as an LED classdev, and packs pattern commands through `ptrn_gen_cmd`.

## Dependencies
It references `struct led_classdev`, `struct regmap`, `struct i2c_client`, and `struct gpio_desc`. The header relies on includers or the C file to provide full type declarations and LED core definitions.

## Integration Points
The LP3952 driver integrates with I2C, regmap, GPIO descriptors, and the LED class. Pattern-generation fields tie LED brightness/current behavior to chip-specific command encoding.

## Risks
Bitfield layout in `ptrn_gen_cmd` is compiler- and endianness-sensitive unless carefully matched to driver writes through the byte view. Register constants must match the device datasheet. Channel enum ordering must match hardware bit assignments.

## Test/Build Signals
Build with the LP3952 driver. Runtime signals include register reset/enable, per-channel brightness changes, pattern generation, enable GPIO handling, and regmap write verification.
