# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/led.c

## Purpose

This file connects the MVM device LED to the Linux LED class. It registers a single radio LED, maps LED brightness to firmware or CSR LED control, synchronizes LED state after firmware start, and unregisters/free resources on exit.

## Important APIs/Data Structures

- Public entry points are `iwl_mvm_leds_init()`, `iwl_mvm_leds_sync()`, and `iwl_mvm_leds_exit()`.
- Internal helpers are `iwl_mvm_send_led_fw_cmd()`, `iwl_mvm_led_set()`, and `iwl_led_brightness_set()`.
- State lives in `mvm->led`, `mvm->init_status`, `mvm->trans`, and firmware capability `IWL_UCODE_TLV_CAPA_LED_CMD_SUPPORT`.
- Firmware LED control uses `struct iwl_led_cmd` with `WIDE_ID(LONG_GROUP, LEDS_CMD)`; legacy direct control writes `CSR_LED_REG`.

## Control Flow

- `iwl_mvm_leds_init()` validates the module LED mode, optionally disables LED support, allocates a LED name from the wiphy name, sets classdev callbacks and radio trigger, registers with `led_classdev_register()`, and marks init complete.
- LED brightness changes enter `iwl_led_brightness_set()`, which extracts `struct iwl_mvm` from the classdev and calls `iwl_mvm_led_set()`.
- `iwl_mvm_led_set()` prefers the firmware LED command when supported; otherwise it writes the transport CSR LED register directly.
- `iwl_mvm_leds_sync()` replays the current classdev brightness after firmware startup for devices that control LEDs through firmware.
- `iwl_mvm_leds_exit()` unregisters the LED classdev, frees the allocated name, and clears the init-complete bit.

## Dependencies

- Linux LED class APIs and mac80211 radio LED trigger naming.
- MVM firmware-running checks and command send path.
- Transport CSR write support and device-family information.
- iwlwifi module parameter `led_mode` and LED mode constants.

## Integration Points

- Runtime firmware bring-up calls `iwl_mvm_leds_sync()` so LED state is restored after firmware restarts.
- Userspace LED controls and kernel triggers interact through the registered `led_classdev`.
- Devices with firmware LED command support integrate through `LEDS_CMD`; older devices use CSR register writes.

## Risks

- `iwl_mvm_send_led_fw_cmd()` skips commands when firmware is not running, so sync after startup is necessary for firmware-controlled LEDs.
- Blink mode is explicitly unsupported and falls back to RF-state behavior; user expectations around blinking may not be met.
- Name allocation and classdev registration failures must leave no init-status bit set and must free allocated memory.
- Direct CSR writes are only appropriate for older control paths; choosing the wrong path can fail silently or race firmware ownership.

## Test/Build Signals

- Build signal: requires LED class, CSR, and firmware LED command definitions.
- Init tests should cover disabled, default/RF-state, unsupported blink fallback, invalid mode, allocation failure, and classdev registration failure.
- Runtime signal: changing LED brightness should issue `LEDS_CMD` on capable firmware-running devices or write `CSR_LED_REG` on legacy devices.
- Restart signal: after firmware startup, `iwl_mvm_leds_sync()` should preserve the existing brightness without requiring a new user-triggered brightness change.
