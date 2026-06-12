# Research: sources/linux/drivers/net/wireless/ath/carl9170/led.c

## Purpose

`led.c` controls the CARL9170 GPIO-backed LEDs and optionally registers Linux LED class devices for mac80211 TX and association triggers. It provides both low-level GPIO initialization and delayed-work based blink coalescing.

## Important APIs and data structures

- `carl9170_led_set_state(struct ar9170 *ar, u32 led_state)` writes the GPIO port-data register.
- `carl9170_led_init(struct ar9170 *ar)` configures GPIO 0/1 as outputs and turns LEDs off.
- Under `CONFIG_CARL9170_LEDS`, `carl9170_led_register()` creates LED class devices, `carl9170_led_unregister()` tears them down, and `carl9170_led_update()` applies coalesced LED state to hardware.
- `struct carl9170_led` fields in `struct ar9170` track name, class device, registration state, last brightness, and toggle count.

## Control flow

Driver registration calls `carl9170_led_init()` after mac80211 registration and debugfs setup. If LED class support is enabled, `carl9170_led_register()` initializes delayed work and registers LED 0 as TX. LED 1 is registered as association unless the device feature flags indicate `CARL9170_ONE_LED`.

Brightness changes enter `carl9170_led_set_brightness()`, which records toggles and schedules delayed work when the device accepts commands. `carl9170_led_update()` locks `ar->mutex`, computes a GPIO bitmask from registered LEDs with active or toggled state, writes it through `carl9170_led_set_state()`, and reschedules itself with a shorter blink delay when activity was observed.

## Dependencies

- Internal headers: `carl9170.h` and `cmd.h`.
- Hardware constants: `AR9170_GPIO_REG_PORT_TYPE`, `AR9170_GPIO_REG_PORT_DATA`, `AR9170_NUM_LEDS`, and feature bit `CARL9170_ONE_LED`.
- Kernel/mac80211 APIs: LED class device registration, `ieee80211_get_tx_led_name()`, `ieee80211_get_assoc_led_name()`, delayed work, and wiphy device naming.

## Integration points

- `main.c` calls `carl9170_led_init()` and optional `carl9170_led_register()` during `carl9170_register()`, and optional `carl9170_led_unregister()` during `carl9170_unregister()`.
- `main.c` also cancels `led_work` on stop/restart and calls `carl9170_led_set_state(ar, 0)` when stopping hardware.
- Hardware access goes through the common register-write command path.

## Risks

- LED updates are skipped when `IS_ACCEPTING_CMD(ar)` is false, so visual state can lag during shutdown or restart until stop explicitly clears GPIO state.
- Blink timing is heuristic and depends on toggle count; high trigger rates compress delay to a minimum computed value.
- LED class callbacks can arrive while unregistering; `registered` checks and delayed-work cancellation are the main guards.
- A failed second LED registration unwinds the first LED via `carl9170_led_unregister()`, which must remain safe for partially initialized state.

## Test and build signals

- Build coverage differs with `CONFIG_CARL9170_LEDS`.
- Runtime signals include GPIO port type write success, LEDs off after initialization, LED class entries named `carl9170-<wiphy>::tx` and `::assoc`, and trigger-driven blinking without command failures.
- Unregister/restart paths should show no delayed-work use-after-free warnings.
