# Research: sources/linux/drivers/input/keyboard/gpio_keys_polled.c

## Purpose
This companion driver handles GPIO buttons that cannot generate interrupts. It polls GPIO descriptors at a configured interval, debounces each button, and reports EV_KEY, EV_REL, or EV_ABS input events.

## Important APIs/Data Structures
- `struct gpio_keys_button_data`: per-button GPIO descriptor, last state, debounce counter, and threshold.
- `struct gpio_keys_polled_dev`: input device, backing device, platform data, seen-bit masks for relative/absolute axes, and flexible per-button state.
- `gpio_keys_polled_get_devtree_pdata()`: converts child firmware nodes into `gpio_keys_platform_data`.

## Control Flow
Probe gets platform data or builds it from firmware children, validates `poll_interval`, allocates state and input, configures identity/open/close callbacks, requests each GPIO, sets debounce thresholds, registers input capabilities and ABS ranges, sets up input polling, registers input, reads initial button states, and syncs.

On each poll, relative/absolute seen masks are cleared, each button either repeats its cached state until the debounce threshold is reached or reads its GPIO and emits a new state, then unreported REL/ABS axes are reset to zero and the input device is synced.

## Dependencies
- Platform/OF compatible `gpio-keys-polled`, GPIO descriptor and legacy GPIO APIs, input polling, and `gpio_keys_platform_data`.
- Firmware properties include `poll-interval`, `label`, child `linux,code`, `linux,input-type`, `linux,input-value`, `debounce-interval`, and optional `autorepeat`.

## Integration Points
- Registers platform driver `gpio-keys-polled`.
- Shares button description structures with interrupt-driven `gpio_keys.c` but explicitly rejects wakeup buttons.
- Uses optional platform-data enable/disable callbacks from input open/close.

## Risks
- Wakeup is unsupported and probe fails if any button requests it.
- Polling can miss short pulses shorter than the poll interval.
- REL/ABS handling emits zero for axes not seen in a poll, which is appropriate for momentary direction buttons but must match board semantics.
- The child-node iteration is parallel to the already-built pdata array; malformed child counts or ordering can misassign GPIOs.

## Test/Build Signals
- Build needs GPIO, platform, input polling, and property APIs.
- Runtime validation should check required `poll-interval`, debounce thresholds, initial-state reporting, REL/ABS reset behavior, and no wakeup-source usage.
