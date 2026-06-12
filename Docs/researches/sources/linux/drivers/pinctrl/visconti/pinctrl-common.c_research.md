# Research: sources/linux/drivers/pinctrl/visconti/pinctrl-common.c

## Purpose
This file implements the shared Toshiba Visconti pinctrl core. SoC-specific files provide pin, group, function, GPIO mux, and unlock data; this common layer registers the pinctrl device and implements pin configuration and pinmux operations.

## Important APIs/Data Structures
The private `struct visconti_pinctrl` stores the I/O base, device pointer, registered `pinctrl_dev`, descriptor, SoC `devdata`, and a spinlock protecting register updates. Public entry point `visconti_pinctrl_probe()` accepts `struct visconti_pinctrl_devdata`.

Important operation tables are `visconti_pinconf_ops`, `visconti_pinctrl_ops`, and `visconti_pinmux_ops`. `visconti_pin_config_set()` supports bias pull-up, pull-down, disable, and drive strength values 2, 4, 8, 16, 24, and 32 mA. Drive strength is encoded into a 4-bit field using `DSEL_MASK`.

## Control Flow
`visconti_pinctrl_probe()` allocates private state, maps the first platform I/O resource, copies pin descriptors from SoC data, fills a `pinctrl_desc`, registers it with `devm_pinctrl_register_and_init()`, optionally calls the SoC unlock hook, and finally enables pinctrl.

Configuration calls lock registers, update pull-select/pull-enable or drive-strength fields, and unlock. Group configuration iterates over every pin in the selected group. Muxing writes the group's mux value into the configured register mask. GPIO requests use the per-pin `gpio_mux` table.

## Dependencies
It depends on Linux OF, I/O, platform-device, pinctrl, pinmux, generic pinconf, and local `pinctrl-common.h`. It also uses nearby core/pinconf/pinctrl utility headers for registration and DT map conversion.

## Integration Points
SoC drivers call `visconti_pinctrl_probe()` from their platform probe. Device-tree pin states are parsed with `pinconf_generic_dt_node_to_map_group`. GPIO integration occurs through `gpio_request_enable` and the SoC-provided GPIO mux table.

## Risks
`visconti_gpio_request_enable()` indexes `gpio_mux` by absolute pin number, so the SoC table must cover all requestable pins. Invalid drive strengths return `-EINVAL`; unsupported config params return `-EOPNOTSUPP`. Register updates are protected by one spinlock, but incorrect SoC offsets or shifts can still corrupt unrelated pins.

## Test/Build Signals
Build signals include successful linkage with SoC files and generic pinctrl infrastructure. Runtime signals include resource mapping, pinctrl registration, pinctrl enablement, correct DT group parsing, and successful bias/drive/mux changes under GPIO and peripheral pin states.
