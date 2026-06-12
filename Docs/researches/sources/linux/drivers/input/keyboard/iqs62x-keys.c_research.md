# Research: sources/linux/drivers/input/keyboard/iqs62x-keys.c

## Purpose
Azoteq IQS620A/621/622/624/625 key and switch input driver. It maps parent MFD event flags into EV_KEY and EV_SW reports, including hall switches and wheel movement.

## Important APIs and Data Structures
`struct iqs62x_keys_private` stores the parent core, input device, notifier, switch descriptors, keycode array, key count, and last wheel interval. `struct iqs62x_switch_desc` describes each optional hall switch child node. The driver relies on `iqs62x_events[]` and product descriptors from the MFD header.

## Control Flow
Probe parses `linux,keycodes` and optional `hall-switch-north`/`hall-switch-south` children, allocates input capabilities, initializes event masks in the parent regmap, registers input, and joins the parent blocking notifier chain. Notifier callbacks reinitialize after reset, report mapped key flags, report switch flags, and emulate wheel key release when the interval changes.

## Dependencies
Depends on the IQS62x MFD core, regmap, blocking notifier chains, firmware property APIs, and input core.

## Integration Points
Platform driver `iqs62x-keys` is a child of the IQS62x core. It modifies parent event-mask registers so only configured keys/switches are unmasked.

## Risks
Indexing assumes `linux,keycodes` order matches `iqs62x_events`. Product-specific event registers change behavior, especially IQS624 wheel handling. Reset reinitialization failure returns `NOTIFY_BAD`, which can affect notifier callers.

## Test and Build Signals
Test signals include property parsing failures for too many/missing keycodes, initial hall switch state reporting, notifier-driven key/switch events, reset reinitialization, and wheel release emulation.
