# Research: sources/linux/drivers/leds/trigger/ledtrig-tty.c

## Purpose
This trigger drives LEDs from TTY device activity and modem-control line state, such as UART RX/TX, CTS, DSR, DCD, and RNG.

## Important APIs/Data Structures
`struct ledtrig_tty_data` stores the LED, selected tty name, tty kref, delayed work, mode bitmask, last counters, and state. `enum led_trigger_tty_state` tracks stopped/waiting/running states, and `enum led_trigger_tty_modes` defines RX, TX, CTS, DSR, DCD, and RNG mode bits. Sysfs attributes include `ttyname` and generated boolean attributes for each mode.

## Control Flow
Activation allocates state and starts delayed work. Writing `ttyname` resolves a tty and restarts monitoring. The work function waits for any pending tty lookup, samples icount/modem state, compares RX/TX deltas, updates LED brightness or blink behavior, and reschedules itself. Deactivation cancels work, drops tty references, and frees state.

## Dependencies
The file depends on LED trigger APIs, TTY core lookup/reference APIs, tty driver counters, delayed work, completion/wait helpers, and sysfs attributes.

## Integration Points
Users select the `tty` trigger and bind it to names such as `ttyS0`. The trigger integrates serial activity with arbitrary LED class devices without serial-driver-specific LED code.

## Risks
TTY names can disappear or be renamed, so reference and completion handling must avoid use-after-free. Polling interval and counter semantics affect missed bursts. Modem-control support varies by tty driver, so CTS/DSR/DCD/RNG modes may be unsupported or stale on some devices.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_TTY`. Runtime signals include `tty` trigger attributes, successful tty binding, LED response to serial RX/TX, and cleanup without references after trigger removal.
