# Research: sources/linux/drivers/net/wireless/ath/ath10k/leds.h

## Purpose

This header declares the ath10k LED lifecycle interface and provides no-op inline fallbacks when `CONFIG_ATH10K_LEDS` is disabled. It lets core code call LED registration, start, and unregister functions without scattering preprocessor checks through the caller.

## Important APIs/Data Structures

- When `CONFIG_ATH10K_LEDS` is enabled, the header declares `ath10k_leds_unregister`, `ath10k_leds_start`, and `ath10k_leds_register`.
- When LED support is disabled, the same functions are defined as static inline no-ops, with start/register returning zero and unregister doing nothing.
- The only included local dependency is `core.h`, which supplies `struct ath10k`.

## Control Flow

- Compile-time configuration selects either external function declarations implemented by `leds.c` or inline stubs.
- Callers can unconditionally invoke the LED lifecycle around device setup/start/teardown. With LED support disabled, those calls compile away or return success.
- Runtime hardware support is not decided here; enabled builds still rely on `leds.c` checking `ar->hw_params.led_pin`.

## Dependencies

- Depends on `CONFIG_ATH10K_LEDS` to decide whether real LED functions are linked.
- Depends on `struct ath10k` from `core.h`.
- The real implementation depends on Linux LED and WMI GPIO support, but this header intentionally hides those details from callers.

## Integration Points

- Core ath10k lifecycle code includes this header to register LEDs, restore LED GPIO state on start, and unregister LEDs on teardown.
- Kconfig/Makefile wiring must compile `leds.c` when `CONFIG_ATH10K_LEDS` is set; otherwise the inline stubs prevent unresolved symbols.
- Hardware parameter tables determine actual LED availability independently from the compile-time option.

## Risks

- Disabled builds return success from register/start stubs, so callers cannot distinguish "feature compiled out" from "LED setup succeeded."
- If `CONFIG_ATH10K_LEDS` is enabled but `leds.c` is not linked, the external declarations would become link errors.
- Including `core.h` in a small feature header can increase dependency coupling and rebuild scope.
- Runtime LED capability still depends on `hw_params.led_pin`; callers must not infer LED presence from a successful return alone.

## Test/Build Signals

- Build signal: both `CONFIG_ATH10K_LEDS=y/m` and disabled configurations should compile callers without conditional code.
- Enabled signal: calls should resolve to the implementations in `leds.c` and expose LEDs only for devices with nonzero `led_pin`.
- Disabled signal: calls should compile to no-op behavior and should not require Linux LED subsystem symbols from ath10k callers.
