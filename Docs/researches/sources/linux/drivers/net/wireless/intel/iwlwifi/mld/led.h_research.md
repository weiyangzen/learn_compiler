# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/led.h

## Purpose
This header exposes LED lifecycle hooks for MLD and provides no-op stubs when LED support is not compiled.

## Important APIs/data structures
- `iwl_mld_leds_init()`
- `iwl_mld_leds_exit()`
- `iwl_mld_led_config_fw()`

## Control flow
With `CONFIG_IWLWIFI_LEDS`, the functions are implemented in `led.c`. Without it, init returns success and exit/configuration do nothing, allowing callers to stay unconditional.

## Dependencies
It depends on `mld.h` for `struct iwl_mld`. The implementation side depends on the LED class and firmware LED command APIs.

## Integration points
`mld.c` uses init and exit during op_mode start/stop. `fw.c` calls firmware LED configuration during firmware startup. The conditional stub pattern keeps those files free of local preprocessor branches.

## Risks
Callers must not assume an LED was registered just because init returned zero; no-op mode is also success. Firmware LED state is meaningful only when `mld->led.name` exists in the compiled implementation.

## Test/build signals
Both LED-enabled and LED-disabled configurations should compile. In LED-disabled builds, op_mode start/stop and firmware startup should not reference missing LED class symbols.
