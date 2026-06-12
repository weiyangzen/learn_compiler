# Research: sources/linux/drivers/input/touchscreen/wacom_w8001.c

## Purpose
This file implements the Wacom W8001 serial touchscreen/digitizer driver. It supports pen, eraser, single-touch, and two-finger touch packets over serio, creating separate input devices for pen and touch capabilities when present.

## Important APIs/Data Structures
- `struct w8001_coord` is the decoded pen or touch coordinate state.
- `struct w8001_touch_query` stores touch sensor limits and sensor type from the query response.
- `struct w8001` stores serio state, command completion, packet buffers, discovered limits, input devices, current tool type, and open count.
- `w8001_interrupt()` is the byte-wise parser for pen, control, single-touch, and two-finger packets.
- `w8001_command()`, `w8001_setup_pen()`, and `w8001_setup_touch()` detect capabilities and configure input devices.

## Control Flow
Connect allocates pen and touch input devices, opens serio, sends stop/query commands, then probes pen and touch support. Pen setup parses a query packet to establish axis and pressure ranges. Touch setup sends a touch query, chooses packet length and multitouch setup from `sensor_id`, and scales touch coordinates to pen ranges when both exist. Open sends the start command when the first input device opens; close sends stop when the last closes.

## Dependencies
The driver depends on serio RS232 protocol `SERIO_W8001`, completions for command responses, input multitouch helpers, mutex protection around open/close, and Wacom packet formats.

## Integration Points
It registers with the serio subsystem and may expose two input devices named from a shared `Wacom Serial ...` basename. The pen and touch devices share one serial stream and one `struct w8001`, so `open_count` coordinates hardware start/stop across both.

## Risks
Packet framing is byte-oriented and resets on invalid lead bytes or unexpected lengths, so serial noise can drop state. Tool disambiguation between eraser and second stylus button is heuristic. Two-finger touch supports only two slots and preserves older single-touch emulation when no stylus is in proximity.

## Test/Build Signals
Build with W8001 serio support. Runtime signals include successful query responses, registration of pen and/or touch devices, correct start/stop commands across multiple opens, and valid pen, eraser, one-finger, and two-finger event sequences depending on hardware.
