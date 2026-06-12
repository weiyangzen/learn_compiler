# Research: sources/linux/drivers/pinctrl/pinmux.c

## Purpose
This is the pinmux core implementation used by the Linux pinctrl subsystem. It validates driver pinmux operations, translates machine/DT maps into settings, arbitrates mux and GPIO ownership of pins, applies and disables mux settings, exposes debugfs inspection/control files, and optionally provides generic function storage helpers.

## Important APIs and Data Structures
The public internal APIs include `pinmux_check_ops()`, `pinmux_validate_map()`, `pinmux_can_be_used_for_gpio()`, `pinmux_request_gpio()`, `pinmux_free_gpio()`, `pinmux_gpio_direction()`, `pinmux_map_to_setting()`, `pinmux_enable_setting()`, and `pinmux_disable_setting()`. Generic-function helpers include `pinmux_generic_get_function_count()`, `pinmux_generic_get_function_name()`, `pinmux_generic_get_function_groups()`, `pinmux_generic_add_function()`, `pinmux_generic_add_pinfunction()`, `pinmux_generic_remove_function()`, and `pinmux_generic_free_functions()`. Key state lives in `struct pin_desc`, `struct pinctrl_setting`, `struct pinctrl_setting_mux`, and the `pin_function_tree` radix tree.

## Control Flow
Registration validation checks required `pinmux_ops` callbacks and function names. Map conversion resolves a function name to a selector, verifies the selected or default group, and stores selectors in the setting. Enabling a setting gets group pins, requests each pin, marks each pin descriptor with the active mux setting, and calls the driver's `set_mux()`. On errors it clears mux settings and frees pins already requested. GPIO requests use the same `pin_request()` core with a GPIO owner string and optional driver GPIO hooks. Disabling frees pins only when the descriptor still points at the setting being disabled.

## Dependencies
The file depends on `core.h` pin descriptor helpers, pinctrl and pinmux public headers, Linux module refcounting, mutex guards, radix trees, debugfs, seq_file, and memory allocation helpers. Debugfs and generic function sections are gated by `CONFIG_DEBUG_FS` and `CONFIG_GENERIC_PINMUX_FUNCTIONS`.

## Integration Points
It is called by the pinctrl core when registering controllers, parsing maps, enabling states, disabling states, and servicing GPIO range requests. Driver callbacks in `struct pinmux_ops` provide hardware-specific behavior. Generic pinmux functions integrate with drivers that set `CONFIG_GENERIC_PINMUX_FUNCTIONS` and store function descriptors in the controller's radix tree.

## Risks
Ownership semantics are subtle around `strict`, `function_is_gpio`, mux use counts, and GPIO owners; regressions can allow unsafe sharing or block valid GPIO use. Error unwinding in `pinmux_enable_setting()` must keep module refcounts and pin owners balanced. The debugfs `pinmux-select` path calls `set_mux()` directly, so it bypasses normal pin ownership bookkeeping. There is also an apparent duplicated `setting->data.mux.group);` statement in the warning path of `pinmux_disable_setting()`, which would be a build-breaking syntax issue if present in the compiled source.

## Test and Build Signals
Build signals include successful compilation under `CONFIG_PINMUX`, with and without debugfs and generic function support. Runtime validation should cover mux state selection, failed requests, GPIO request/free paths, strict vs non-strict controllers, debugfs listings, debugfs manual selection, and generic function add/remove behavior.
