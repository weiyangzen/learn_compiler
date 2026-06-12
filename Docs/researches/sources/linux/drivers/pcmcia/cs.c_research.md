# Research: sources/linux/drivers/pcmcia/cs.c

## Purpose
This file is the PCMCIA Card Services socket core. It registers socket devices, creates one management thread per socket, sequences card power/reset/insert/remove/suspend/resume, exposes the `pcmcia_socket` class, and provides event entry points used by socket drivers and sysfs.

## Important APIs/data structures
- Exported globals include `dead_socket`, `pcmcia_socket_list`, `pcmcia_socket_list_rwsem`, and `pcmcia_socket_class`.
- Exported functions include `pcmcia_register_socket()`, `pcmcia_unregister_socket()`, `pcmcia_parse_events()`, `pcmcia_parse_uevents()`, `pccard_register_pcmcia()`, `pcmcia_reset_card()`, `pcmcia_get_socket()`, and `pcmcia_put_socket()`.
- Module parameters control setup, resume, shutdown, Vcc settle, reset, unreset, and CIS speed timing.
- `pccardd()` is the per-socket kernel thread that serializes hardware and user-triggered events.

## Control flow
Socket registration validates callbacks, assigns a deprecated socket number, initializes device and lock state, calls resource init, starts `pccardd`, triggers initial detect, and request-loads the `pcmcia` module. `pccardd()` initializes the hardware socket to `dead_socket`, registers the socket device and sysfs attributes, then loops consuming hardware events and sysfs events under `skt_mutex`. Detect changes call `socket_detect_change()`, which dispatches to `socket_insert()` or `socket_remove()`. Insert applies power, waits for stable status, selects 3.3 V or 5 V, resets the card, then either calls CardBus allocation or the registered 16-bit callback add method. Shutdown calls callback remove, powers down, clears fake CIS and functions, frees CardBus devices, and checks whether power actually went off. Suspend/resume paths split early/late/complete phases for noirq PM and CardBus replacement handling.

## Dependencies
The file depends on PCMCIA socket operations from hardware drivers, internal resource and CardBus helpers, sysfs socket helpers, kthreads, freezer support, PM callbacks, timers/delays, device classes, locks, and module loading.

## Integration points
Socket drivers call `pcmcia_register_socket()` and report events with `pcmcia_parse_events()`. The 16-bit bus layer in `ds.c` registers `pcmcia_callback` through `pccard_register_pcmcia()`. CardBus support integrates through `cb_alloc()` and `cb_free()`. Sysfs command handling uses `pcmcia_parse_uevents()` to avoid deadlocks by routing operations through `pccardd`.

## Risks
The socket lifecycle is timing- and lock-sensitive. Hardware that cannot remove power triggers danger logs. Detect bouncing is mitigated with a delay only when no card is currently present. `pcmcia_reset_card()` resets only non-CardBus present sockets and assumes callback suspend/resume cooperation. Event state is bit-accumulated under a spinlock, then acted on under `skt_mutex`; missing wakeups or incorrect lock ordering would break hotplug.

## Test/build signals
Build into `pcmcia_core` when `CONFIG_PCCARD` is enabled. Runtime signals include `pcmcia_socketN` devices, `SOCKET_NO` uevents, insertion/ejection notices, CardBus allocation when appropriate, callback add/remove calls from `ds.c`, sysfs command handling, and clean socket class unregister during module exit.
