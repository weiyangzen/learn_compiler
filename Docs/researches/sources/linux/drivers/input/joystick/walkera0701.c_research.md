# Research: sources/linux/drivers/input/joystick/walkera0701.c

## Purpose
This file implements a parallel-port input driver for the Walkera WK-0701 transmitter. It measures pulse timings from parport interrupts and a high-resolution timer, decodes radio-control frame data, validates CRC-like nibbles, and reports transmitter channels as joystick axes/buttons.

## Important APIs and Data Structures
- `struct walkera_dev` stores the 25-nibble frame buffer, IRQ timestamps, frame counter, sampled ACK bit, input device, hrtimer, parport, and pardevice.
- `walkera0701_parse_frame()` validates two frame checksum regions and decodes eight signed channel values plus magic/debug fields.
- `walkera0701_irq_handler()` measures pulse widths, detects sync pulses, records binary and analog nibbles, and starts a timer for ACK sampling.
- `timer_handler()` samples the ACK/status line at `BIN_SAMPLE`.
- `walkera0701_open()` and `walkera0701_close()` claim/release the parport and enable/disable IRQs.

## Control Flow
The parport driver attaches only to the configured `port` module parameter and requires an assigned IRQ. Attach registers an exclusive parport device, negotiates compatibility mode, initializes the hrtimer, creates and registers the input device, and configures six absolute axes plus `BTN_GEAR_DOWN`. Opening the input device claims the parport and enables IRQs. Each falling-edge IRQ measures elapsed time since the last edge; depending on sync state it records binary and analog values or forces resynchronization. A complete 25-entry frame is parsed and reported if checksums pass.

## Dependencies
The driver depends on parport, input, hrtimer, ktime, module parameters, and interrupt delivery from the parallel port. It uses `BUS_PARPORT` identity fields and a single static `struct walkera_dev`, so only one device is supported.

## Integration Points
It registers with `module_parport_driver(walkera0701_parport_driver)`. User integration is via the `port` module parameter. Input reports map decoded values to `ABS_X`, `ABS_Y`, `ABS_Z`, `ABS_THROTTLE`, `ABS_RUDDER`, `ABS_MISC`, and `BTN_GEAR_DOWN`.

## Risks
Correct operation depends on nanosecond pulse timing tolerances and IRQ latency. `hrtimer_try_to_cancel()` returning nonzero forces resync, so timer/IRQ races can drop frames. Only one static device is supported. Frame parsing is dense and checksum failures silently discard frames. The source contains a TODO for proper vendor/product IDs.

## Test and Build Signals
Build requires parport, hrtimer, and input support. Runtime testing needs real transmitter pulses or a pulse generator. Signals include successful parport IRQ detection, frame sync acquisition, valid axis updates, expected gear button transitions, and absence of repeated resync under normal pulse timing.
