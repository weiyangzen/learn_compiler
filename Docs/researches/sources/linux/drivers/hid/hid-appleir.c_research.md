# Research: sources/linux/drivers/hid/hid-appleir.c

## Purpose
This driver decodes Apple IR remote-control HID reports into Linux input key events. Apple remotes do not emit ordinary key-up events and have several packet variants, so the driver maps raw 5-byte packets to media/navigation keys and uses a timer to synthesize key release.

## Important APIs/Data Structures
- `KEY_MASK` and `TWO_PACKETS_MASK` decode key indexes from the final report byte.
- `appleir_key_table[]` maps decoded indexes to Linux key codes such as `KEY_MENU`, `KEY_PLAYPAUSE`, `KEY_FORWARD`, `KEY_BACK`, `KEY_VOLUMEUP`, `KEY_VOLUMEDOWN`, and `KEY_ENTER`.
- `struct appleir` stores the input device, HID device, keymap, key-up timer, spinlock, current pressed key, and pending first packet of a two-packet command.
- `get_key()` decodes a packet byte and returns a negative index for commands that need a second packet.
- `appleir_raw_event()` is the core packet parser.
- `appleir_input_configured()` installs the keymap and input capabilities.

## Control Flow
`appleir_probe()` allocates driver state, forces HID input registration with `HID_QUIRK_HIDINPUT_FORCE`, initializes the lock and key-up timer, parses the descriptor, and starts hardware with default connections plus forced HIDDEV support. All default HID input mappings are suppressed by `appleir_input_mapping()`. In raw events, the driver accepts only 5-byte input reports for claimed input devices. Key-down packets beginning `25 87 ee` release any prior key, decode either the current packet or a saved first packet from a two-packet command, emit key down, and arm a timer for release after `HZ / 8`. Repeat packets beginning `26` re-emit the current key and rearm the timer. Packets beginning `25 87 e0` log a possible flat battery condition. The remove path stops HID hardware and synchronously deletes the key-up timer.

## Dependencies
- Uses HID raw-event callbacks and HID driver matching for Apple IR control product IDs.
- Uses the input subsystem for key events, repeat capability, keymap metadata, and input synchronization.
- Uses a timer to synthesize release events and a spinlock to protect `current_key` against timer/raw-event concurrency.
- Depends on Apple IR product IDs from `hid-ids.h`.

## Integration Points
- Registered as the `appleir` HID driver for five Apple IR control IDs.
- Integrates with evdev as a key-only input device with repeat capability.
- Lets `hidraw` and `hiddev` continue seeing reports by returning `0` from `appleir_raw_event()`.
- Forces HID input and HIDDEV paths so remotes with unusual descriptors still produce an input device and legacy HIDDEV access.

## Risks
- `appleir_raw_event()` clears `prev_key_idx` outside the spinlock for non-keydown paths, while keydown processing uses the spinlock; this is probably low risk but is shared state.
- Repeat packets use `current_key` without checking it is nonzero, so malformed repeat-only streams could attempt to report key code zero.
- Release timing is fixed at one eighth of a second; remotes with different repeat cadence may feel too sticky or too short.
- Packet decoding is based on observed byte sequences from several remotes, not a general HID descriptor mapping.
- A flat-battery packet is logged as an error, which could be noisy if a device repeatedly sends that state.

## Test/Build Signals
- Build signal: the file should compile with HID, input, timer, and spinlock support.
- Runtime signal: each supported Apple IR product ID should create an input device with the expected media/menu key bits.
- Runtime signal: single-packet commands should generate press and timer-driven release events.
- Runtime signal: two-packet middle/play variants should resolve through `prev_key_idx` and emit `KEY_ENTER` or `KEY_PLAYPAUSE` as appropriate.
- Regression signal: hidraw/HIDDEV consumers should still receive raw reports because the driver does not consume them exclusively.
