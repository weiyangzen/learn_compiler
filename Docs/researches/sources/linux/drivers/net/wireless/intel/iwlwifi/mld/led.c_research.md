# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/led.c

## Purpose
This file implements optional Linux LED class integration for MLD devices. It registers a radio LED device, maps brightness changes to firmware `LEDS_CMD`, and restores LED state when firmware is configured.

## Important APIs/data structures
- `iwl_mld_leds_init()` registers `mld->led` and configures the default radio trigger.
- `iwl_mld_led_config_fw()` sends current brightness to firmware after firmware startup/configuration.
- `iwl_mld_leds_exit()` unregisters and frees LED state.
- `iwl_mld_send_led_fw_cmd()` sends async `LEDS_CMD` with on/off status.

## Control flow
Initialization reads `iwlwifi_mod_params.led_mode`. Unsupported blink mode falls back to RF-state mode; disable mode returns without registration. Registered LEDs use `iwl_led_brightness_set()` as the brightness callback, which checks firmware running state and sends an async firmware command. Firmware configuration calls `iwl_mld_led_config_fw()` to push current brightness after startup.

## Dependencies
The file depends on Linux LED class APIs, mac80211 radio LED trigger naming, firmware LED API, `mld.h`, and `hcmd.h`.

## Integration points
`mld.c` calls init/exit around op_mode lifetime. `fw.c` calls `iwl_mld_led_config_fw()` during firmware configuration. The feature is conditionally compiled through `led.h`.

## Risks
LED commands are skipped if firmware is not running. Async command failures are warning-only, so LED state may diverge from firmware without blocking driver operation. Memory for `mld->led.name` must be freed on registration failure and exit.

## Test/build signals
Build with and without `CONFIG_IWLWIFI_LEDS`. Runtime signals include successful LED class registration, no async `LED command failed` warnings, correct behavior for `led_mode=disable`, and brightness restoration after firmware restart.
