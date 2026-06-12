# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/led.c

## Purpose
`led.c` implements optional Linux LED class integration for DVM devices. It enables the hardware LED register, registers a per-wiphy LED class device, maps brightness and blink requests into firmware LED commands, and supports either throughput-driven blinking or RF-state LED triggers.

## Important APIs/Data Structures
The public functions are `iwlagn_led_enable()`, `iwl_leds_init()`, and `iwl_leds_exit()`. `iwl_blink[]` is a throughput-to-blink-time table used with mac80211's throughput LED trigger. `iwl_led_brightness_set()` and `iwl_led_blink_set()` are `led_classdev` callbacks. `iwl_led_cmd()` builds LED on/off timing and updates `priv->blink_on` and `priv->blink_off`. `iwl_send_led_cmd()` wraps `struct iwl_led_cmd` in an async `REPLY_LEDS_CMD`.

## Control Flow
During mac80211 registration, `iwl_leds_init()` checks the global LED module parameter and device default mode. It allocates a LED name from the wiphy name, installs brightness/blink callbacks, selects a default trigger, and registers the class device.

When userspace or a trigger changes LED state, the LED callback calls `iwl_led_cmd()`. That routine rejects updates before `STATUS_READY`, suppresses duplicate on/off settings, converts solid-on requests to the firmware's solid value, applies hardware blink compensation from `mac_cfg->base->led_compensation`, then sends the async firmware command. Unregistration calls `led_classdev_unregister()` and frees the allocated LED name.

## Dependencies
The file depends on Linux LED, netdevice, skb, mac80211, and unaligned/kernel headers, plus `iwl-io.h`, `iwl-trans.h`, `iwl-modparams.h`, `dev.h`, and `agn.h`. It uses CSR LED register definitions, `iwl_dvm_send_cmd()`, mac80211 LED trigger helpers, and `iwlwifi_mod_params.led_mode`.

## Integration Points
`mac80211.c` calls `iwl_leds_init()` before `ieee80211_register_hw()` and `iwl_leds_exit()` when unregistering. `iwlagn_mac_start()` calls `iwlagn_led_enable()` after the device is up. The LED state is stored in `struct iwl_priv` only when `CONFIG_IWLWIFI_LEDS` is enabled; `led.h` provides no-op stubs otherwise.

## Risks
LED commands are async and only guarded by `STATUS_READY`, so callers must tolerate command failure during teardown, RF-kill, CT-kill, or firmware error. Incorrect blink compensation can produce unexpected visual rates. The LED name is dynamically allocated and must be freed on registration failure and exit. Hardware register masking in `iwl_send_led_cmd()` preserves BSM control bits and should not accidentally alter unrelated CSR state.

## Test/Build Signals
Build with `CONFIG_IWLWIFI_LEDS=y` should compile the callbacks and class-device code; builds without it should use the stubs in `led.h`. Runtime signals include a registered LED named from the wiphy, successful throughput or RF-state trigger operation, no duplicate command spam for unchanged blink settings, and clean removal without leaked LED names or class-device warnings.
