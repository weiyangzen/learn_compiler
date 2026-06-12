# Research: sources/linux/include/pcmcia/ss.h

## Purpose
`ss.h` defines the PCMCIA/CardBus socket-services interface. It describes socket status flags, socket configuration state, I/O and memory window mappings, socket operation callbacks, and the central `pcmcia_socket` object.

## Important APIs/Data Structures
- Socket state flags such as `SS_DETECT`, `SS_READY`, `SS_POWERON`, `SS_CARDBUS`, and voltage/card capability bits report card and socket status.
- `socket_state_t` captures socket flags, card-status-change mask, Vcc/Vpp, and I/O IRQ.
- `pccard_io_map`, `pccard_mem_map`, and `io_window_t` describe configured socket windows.
- `struct pccard_operations` supplies low-level socket operations: init, suspend, status, set socket, set I/O map, and set memory map.
- `struct pcmcia_socket` stores socket state, resource windows, CIS cache, capabilities, bridge hooks, event thread state, locks, PCMCIA device lists, and embedded device model state.
- Public functions include `pcmcia_parse_events()`, `pcmcia_register_socket()`, and `pcmcia_unregister_socket()`.

## Control Flow
Socket drivers fill `pcmcia_socket`, assign operation tables and resource operations, and register with `pcmcia_register_socket()`. Hardware interrupts call `pcmcia_parse_events()` with insertion, removal, ready, or status-change bits. The core event thread serializes socket changes, updates resources, and coordinates client devices. Unregister waits for socket release completion.

## Dependencies
The header depends on Linux device, scheduler/completion, mutex, optional PCI/CardBus definitions, resource structures, lists, spinlocks, and atomics. It is consumed by both generic PCMCIA core code and socket-controller drivers.

## Integration Points
`ss.h` underpins `ds.h` PCMCIA devices and SoC socket wrappers. It integrates with CardBus through optional PCI fields and bridge-tuning hooks, and with resource allocation via `pccard_static_ops` or `pccard_nonstatic_ops`.

## Risks
Socket locking is explicitly non-trivial, with `skt_mutex`, `ops_mutex`, and `thread_lock` protecting different state. Event bits and sysfs events must be synchronized. Conditional fields under `CONFIG_PCMCIA` and `CONFIG_CARDBUS` mean code must not assume every member exists in all configurations.

## Test/Build Signals
Compile socket drivers with PCMCIA and CardBus option combinations. Runtime signals include socket registration, card insertion/removal event delivery, I/O and memory window setup, resource allocation through the chosen resource ops, and clean teardown with `socket_released`.
