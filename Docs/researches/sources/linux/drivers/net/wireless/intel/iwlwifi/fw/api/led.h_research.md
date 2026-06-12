# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/led.h

## Purpose

This header defines the firmware LED switching command payload for the legacy LED command interface.

## Important APIs/data structures

- `struct iwl_led_cmd` contains a single little-endian `status` field indicating LED on/off state for `LEDS_CMD`.

## Control flow

Callers populate `status` and send `LEDS_CMD` when driver LED policy changes. The header itself contains no executable flow; firmware interprets the command payload.

## Dependencies

It relies on kernel endian types and packed structure attributes supplied by includers. The corresponding command ID is declared in `commands.h`.

## Integration points

Driver LED trigger or device state code can use this payload to ask firmware to switch the hardware LED. It is part of the legacy command group and is intentionally minimal.

## Risks

The risk surface is small, but callers must use the firmware's expected status encoding and avoid sending the command on devices or firmware versions that do not support LED control.

## Test/build signals

Build signals are successful compilation of LED command senders. Runtime signals are accepted `LEDS_CMD` responses and observable LED state changes on hardware with firmware-controlled LEDs.
