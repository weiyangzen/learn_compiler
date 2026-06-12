# Research: sources/linux/drivers/input/joystick/db9.c

## Purpose
This parallel-port driver supports DB9-era joysticks and pads, including Atari/Commodore/Amiga-style sticks, Sega Genesis pads, Amiga CD32 pads, and Sega Saturn/DPP adapters. It is configured by module parameters that bind parport numbers to controller modes.

## Important APIs/data structures
`struct db9_config` stores module arguments, `struct db9_mode_data` describes each supported mode, and `struct db9` owns the parport device, timer, input devices, mode, mutex, and usage count. `db9_modes[]`, `db9_abs[]`, and button arrays describe input capabilities. Saturn support has separate packet helpers such as `db9_saturn_read_packet()` and `db9_saturn_report()`.

## Control flow
`db9_init()` validates configured `dev`, `dev2`, and `dev3` parameters and registers a `parport_driver`. `db9_attach()` matches configured parports, claims an exclusive pardevice, validates mode and bidirectional support, creates one or two input devices, and registers them. `db9_open()` claims the parport and starts a timer; `db9_timer()` polls the selected mode, toggling control/data lines as required and reporting input events; `db9_close()` stops the timer and releases the parport.

## Dependencies
The file depends on the parallel-port subsystem, timer polling at `HZ/100`, input core, mutexes, and microsecond delays for multi-phase protocols such as Genesis 6-button and Saturn.

## Integration points
Users integrate devices by passing module parameters like `<parport#>,<type>`. The driver creates `BUS_PARPORT` input devices and registers as parport driver `db9`, with per-mode product IDs equal to the selected mode.

## Risks
Mode selection is entirely user supplied, so wrong modes can drive the parport lines incorrectly or report nonsense. Saturn packet parsing accepts many device IDs but only maps known layouts. Timer polling and parport direction changes must be balanced across open/close paths.

## Test/build signals
Build requires parport and input support. Runtime signals include successful exclusive parport registration, timer events after evdev open, correct bidirectional-mode rejection on non-tristate ports, and expected button/axis maps for each configured mode.
