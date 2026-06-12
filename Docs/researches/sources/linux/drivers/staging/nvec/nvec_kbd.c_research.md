# Research: sources/linux/drivers/staging/nvec/nvec_kbd.c

## Purpose
Implements the NVEC keyboard child driver, translating EC keyboard events into Linux input key events and controlling the Caps Lock LED through EC commands.

## Important APIs/Data Structures
`struct nvec_keys` stores the input device, notifier block, parent `nvec_chip`, and Caps Lock state. `keycodes[]` is populated from `nvec-keytable.h`. Keyboard subcommands include wake configuration, LED setting, enable, and disable.

## Control Flow
Probe allocates an input device, fills keycode/keybit state, registers it, registers an NVEC notifier, enables the keyboard, configures wake reporting, and clears LEDs with synchronous EC writes. The notifier handles `NVEC_KB_EVT`, decodes normal or extended event size, toggles the Caps Lock LED on press, reports the translated key state, and stops notifier propagation. Input LED events send `SET_LEDS` commands. Remove disables wake reporting and the keyboard, then unregisters the notifier.

## Dependencies
Depends on the NVEC parent API, input subsystem, platform bus, keycode tables, and EC keyboard command semantics.

## Integration Points
Created by the parent MFD cell named `nvec-kbd`. Userspace consumes events through evdev and can set Caps Lock LED state through input LED handling.

## Risks
The driver uses one static `keys_dev`, assuming a single NVEC keyboard. Unknown scan codes can index table entries that map to zero. Caps Lock handling has a firmware workaround that sets multiple LED bits. Probe does not unwind the notifier if later synchronous setup fails, though those failures are not checked.

## Test/Build Signals
Runtime should register an input device named `nvec keyboard`, report key presses/releases, honor Caps Lock LED updates, and stop reporting after remove or keyboard disable.
