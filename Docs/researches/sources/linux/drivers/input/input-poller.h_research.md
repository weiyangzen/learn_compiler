# Research: sources/linux/drivers/input/input-poller.h

## Purpose

`input-poller.h` declares private input-core hooks and the sysfs attribute group for the polling helper implemented in `input-poller.c`.

## Important APIs/Data Structures

- Forward declaration: `struct input_dev_poller`.
- `input_dev_poller_finalize()` sets default intervals before device registration completes.
- `input_dev_poller_start()` starts polling when an input device becomes active.
- `input_dev_poller_stop()` synchronously stops delayed polling work.
- `input_poller_attribute_group` is exported to input core device attribute groups.

## Control Flow

The header has no runtime logic. It lets `input.c` finalize a poller during `input_register_device()`, start it from `input_open_device()` and uninhibit paths, stop it from close/inhibit paths, and include the poller sysfs group in `input_dev_attr_groups`.

## Dependencies

The header depends on `linux/sysfs.h` for `struct attribute_group`. Implementations are in `input-poller.c`; public driver setup APIs are declared in broader input headers, not here.

## Integration Points

This is a private integration point between the input core and polling helper. Drivers attach pollers through public APIs, while the core manages lifecycle through these declarations.

## Risks

Using these functions outside the input core would bypass lifecycle assumptions. Start/stop calls assume the input device mutex and open/inhibit transitions are managed by `input.c`. The attribute group must remain visible only when `input->poller` exists to avoid dereferencing null pollers from sysfs callbacks.

## Test/Build Signals

Build signals are prototype agreement between `input.c` and `input-poller.c`. Runtime signals are indirect: polled devices should expose the `poll` sysfs group, start sampling on open, stop on close/inhibit, and unregister without delayed-work use-after-free.
