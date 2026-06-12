# Research: sources/linux/drivers/input/gameport/gameport.c

## Purpose

`gameport.c` implements the generic Linux gameport bus. It registers gameport devices and gameport protocol drivers with the driver core, measures port speed, provides polling support, handles asynchronous registration/binding events, and exports open/close and registration helpers.

## Important APIs/Data Structures

- `struct gameport` and `struct gameport_driver` are the bus device and driver objects defined by `linux/gameport.h`.
- `gameport_bus` is the driver-core bus with match, probe, remove, and sysfs attribute groups.
- `gameport_list`, `gameport_mutex`, and the event queue coordinate global port/driver state.
- Exported APIs include `__gameport_register_port()`, `gameport_unregister_port()`, `__gameport_register_driver()`, `gameport_unregister_driver()`, `gameport_open()`, `gameport_close()`, `gameport_start_polling()`, `gameport_stop_polling()`, and `gameport_set_phys()`.
- `struct gameport_event` represents deferred port registration or driver attachment work.

## Control Flow

`subsys_initcall(gameport_init)` registers the `gameport` bus. Hardware providers allocate a port and call `gameport_register_port()`, which initializes the device and queues a `GAMEPORT_REGISTER_PORT` event. `gameport_handle_events()` later runs under `gameport_mutex`, adds the port, measures speed using ktime or legacy timing, publishes the device, and lets the driver core attach a matching protocol driver.

Protocol drivers register through `__gameport_register_driver()`. The driver is initially marked ignored to avoid slow synchronous probing, then an attach event is queued. Binding invokes driver `connect()`, and disconnect invokes `disconnect()`. Sysfs `drvctl` can force `none`, `reconnect`, `rescan`, or a named driver bind.

Polling is timer-based. Drivers install a poll handler and interval, and open paths call `gameport_start_polling()` to run periodic callbacks until `gameport_stop_polling()` or `gameport_close()`.

## Dependencies

The file depends on the driver core bus model, workqueues, timers, module refs, mutexes/spinlocks, I/O port helpers, timekeeping, and architecture-specific timing fallbacks. It is the provider of symbols consumed by gameport host and joystick protocol drivers.

## Integration Points

Host drivers such as `ns558`, `lightning`, `emu10k1-gp`, and `fm801-gp` register physical ports. Protocol drivers such as `a3d` register `gameport_driver` instances and may create input devices or child gameports. Sysfs exposes port descriptions and manual driver control.

## Risks

The asynchronous event queue must preserve ordering while suppressing duplicates; stale queued events during unregister can otherwise use freed objects. Parent/child port teardown is non-recursive but subtle. Polling state must be stopped before callbacks or driver data disappear. The local source contains a suspicious extra brace in `gameport_remove_pending_events()`, which would be a build signal to investigate in this tree.

## Test/Build Signals

Build signals include `CONFIG_GAMEPORT` compiling `gameport.o` and exported symbol resolution for gameport drivers. Runtime signals include a registered `gameport` bus, sysfs `description` and `drvctl` attributes, port speed messages, successful binding of protocol drivers, and clean cancellation of `gameport_event_work` on module exit.
