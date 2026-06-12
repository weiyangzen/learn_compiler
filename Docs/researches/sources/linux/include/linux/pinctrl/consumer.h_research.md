# Research: sources/linux/include/linux/pinctrl/consumer.h

## Purpose
`pinctrl/consumer.h` defines the public consumer-side pin control API for devices and GPIO chips to request pins, select named pin states, configure GPIO-backed pins, and switch pin states for power management.

## Important APIs/Data Structures
- Opaque handles are `struct pinctrl` and `struct pinctrl_state`.
- GPIO-facing APIs include `pinctrl_gpio_can_use_line()`, request/free, direction input/output, set/get config.
- Device-facing APIs include `pinctrl_get()`, `pinctrl_put()`, `pinctrl_lookup_state()`, `pinctrl_select_state()`, devm variants, and `pinctrl_select_default_state()`.
- PM helpers include default, init, sleep, and idle state selection when `CONFIG_PM` is enabled.
- Convenience helpers combine get/lookup/select: `pinctrl_get_select()`, `pinctrl_get_select_default()`, `devm_pinctrl_get_select()`, and `devm_pinctrl_get_select_default()`.

## Control Flow
A consumer obtains a pinctrl handle, looks up a named state, selects it, and later releases the handle. The combined helpers perform those steps and unwind on lookup or select failure. GPIO chips call the GPIO-facing APIs as lines are requested or configured. PM paths switch to init, default, sleep, or idle states as device power state changes.

## Dependencies
The header depends on error-pointer helpers, basic types, and `linux/pinctrl/pinctrl-state.h` for standard state names such as `PINCTRL_STATE_DEFAULT`. Full APIs are gated by `CONFIG_PINCTRL`; disabled stubs return permissive success, `NULL`, or no-op behavior.

## Integration Points
It integrates device drivers, GPIO subsystem, pinmux/pinconf core, devres-managed lifetime, and PM state transitions.

## Risks
Disabled stubs can make missing pinctrl support appear nonfatal, so drivers that require pin setup must validate platform assumptions. Convenience helpers return either valid handles or error pointers depending on failures, while disabled `pinctrl_get()` returns `NULL`; callers must use the documented checks. Selecting the wrong state can break GPIO direction, bus pins, or low-power leakage behavior.

## Test/Build Signals
Build signals include `CONFIG_PINCTRL` and `CONFIG_PM` enabled/disabled. Runtime signals include successful default-state selection at probe, GPIO request/config coordination, sleep/idle state transitions, and error handling for missing named states.
