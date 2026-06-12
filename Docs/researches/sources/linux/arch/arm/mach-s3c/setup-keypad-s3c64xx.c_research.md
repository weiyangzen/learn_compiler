# Research: sources/linux/arch/arm/mach-s3c/setup-keypad-s3c64xx.c

## Purpose
Set all the necessary GPK pins to special-function 3: KP_ROW[x].

## Important APIs/Data Structures
- functions: samsung_keypad_cfg_gpio

## Control Flow
The main callable path is organized around samsung_keypad_cfg_gpio.

## Dependencies
- include dependencies: <linux/gpio.h>, "gpio-cfg.h", "keypad.h", "gpio-samsung.h"

## Integration Points
- integration is local: nearby machine files include or link this unit to complete board support

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.

## Test/Build Signals
- Basic build coverage is that `setup-keypad-s3c64xx.c` compiles and links with callers of samsung_keypad_cfg_gpio.
