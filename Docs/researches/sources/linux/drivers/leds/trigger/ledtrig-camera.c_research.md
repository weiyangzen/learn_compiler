# Research: sources/linux/drivers/leds/trigger/ledtrig-camera.c

## Purpose
This file provides simple camera flash and torch LED triggers that kernel camera/flash code can directly turn on or off.

## Important APIs/Data Structures
It defines two global LED triggers with `DEFINE_LED_TRIGGER()`: `ledtrig_flash` and `ledtrig_torch`. It exports `ledtrig_flash_ctrl(bool on)` and `ledtrig_torch_ctrl(bool on)`.

## Control Flow
Module init registers both triggers. The exported control functions call `led_trigger_event()` with `LED_FULL` or `LED_OFF`. Module exit unregisters both triggers.

## Dependencies
The file depends on the LED trigger API and module init/exit support.

## Integration Points
Camera or flash drivers can call the exported GPL control functions to drive LEDs assigned to `flash` or `torch` triggers.

## Risks
This is a global trigger model rather than per-camera state, so multiple camera clients share the same flash/torch trigger events. It provides only binary on/off control.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_CAMERA`. Runtime signals are visible `flash` and `torch` trigger names and LED state transitions when the exported control functions are called.
