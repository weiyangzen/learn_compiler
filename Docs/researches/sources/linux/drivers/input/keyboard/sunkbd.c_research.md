# Research: sources/linux/drivers/input/keyboard/sunkbd.c

## Purpose

This file implements a serio driver for Sun Type 4/5 serial keyboards. It probes keyboard type, reports key events, and handles LED, bell, click, reset, and layout commands over the serial protocol.

## Important APIs/Data Structures

- `sunkbd_keycode[128]` maps Sun scancodes to Linux keycodes.
- `struct sunkbd` stores keymap, input/serio devices, reinit work, wait queue, name/phys strings, keyboard type, enabled flag, and reset/layout handshake state.
- `sunkbd_interrupt()` decodes incoming protocol bytes.
- `sunkbd_event()` sends LED and sound commands in response to input core events.
- `sunkbd_initialize()` resets the keyboard and detects Type 4 vs Type 5 layout.

## Control Flow

Connect allocates state, opens the serio port, sends reset, waits for a response, optionally queries layout, builds the input device identity and capabilities, enables receive processing, and registers the device. The interrupt path handles reset and layout response states first, then protocol bytes: reset schedules reinitialization work, layout marks the next byte as layout data, all-keys-up is ignored, and key bytes report press/release when enabled. Reinit work waits for reset completion and restores LEDs and sound state. Disconnect disables input, cancels work, unregisters input, closes serio, and frees state.

## Dependencies

The file depends on serio, workqueues, wait queues, Linux input, and the Sun keyboard command/response protocol.

## Integration Points

It matches `SERIO_SUNKBD` and also `SERIO_UNKNOWN` for probing. It exposes EV_KEY, EV_LED, EV_SND, and EV_REP, allowing userspace to control lock LEDs, compose LED, bell, and key click.

## Risks

Handshake timing uses fixed waits and volatile state fields. Unknown scancodes generate kernel warnings. Reset events during active use require careful enable/work synchronization to avoid stale LED or sound state.

## Test/Build Signals

Signals include successful reset/type detection, input device naming as `Sun Type N keyboard`, LED and sound command writes, key press/release events, reset-triggered reinit work, and clean serio disconnect.
