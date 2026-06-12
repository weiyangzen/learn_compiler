# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/led.h

## Purpose
`led.h` declares the DVM LED interface and constants shared by the LED implementation and the rest of the driver. It hides LED support behind `CONFIG_IWLWIFI_LEDS`, providing no-op inline functions when LED support is disabled.

## Important APIs/Data Structures
The header forward-declares `struct iwl_priv` and defines LED command constants: `IWL_LED_SOLID`, `IWL_DEF_LED_INTRVL`, `IWL_LED_ACTIVITY`, and `IWL_LED_LINK`. The exported API is `iwlagn_led_enable()`, `iwl_leds_init()`, and `iwl_leds_exit()`.

When `CONFIG_IWLWIFI_LEDS` is disabled, the same functions are defined as empty static inline functions, allowing callers to remain unconditional.

## Control Flow
There is no runtime control flow in the enabled case beyond function declarations. In the disabled case, calls from `mac80211.c` and other files compile into no-ops. This keeps startup, registration, start, stop, and teardown paths independent of the kernel LED configuration.

## Dependencies
The header depends on firmware LED command values from the broader driver command definitions indirectly through the implementation. It uses `cpu_to_le32()` in `IWL_DEF_LED_INTRVL`, so consumers must include it in a context where endian helpers are available.

## Integration Points
`dev.h` includes this header so `struct iwl_priv` can conditionally contain `struct led_classdev` fields. `mac80211.c` calls the initialization and teardown APIs. `led.c` provides the real definitions when configured.

## Risks
The main risk is configuration drift between the stubs and real implementation: callers assume all three functions are always callable. Constants must match firmware expectations, especially `IWL_LED_SOLID` and command ID bits. Because `IWL_DEF_LED_INTRVL` is an endian-converted macro, it should only be assigned to little-endian firmware fields.

## Test/Build Signals
The key signal is successful compilation in both LED-enabled and LED-disabled kernel configurations. Runtime LED behavior should only exist when `CONFIG_IWLWIFI_LEDS` and module LED mode allow it; disabled builds should have no LED registration side effects.
