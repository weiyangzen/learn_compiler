# Research: sources/linux/include/pcmcia/ds.h

## Purpose
`ds.h` exposes the 16-bit PCMCIA Card Services driver interface. It defines how kernel PCMCIA function drivers register, match devices, access CIS tuples, request I/O, IRQ, and memory windows, and enable or disable configured cards.

## Important APIs/Data Structures
- `struct pcmcia_driver` is the bus-driver contract: `probe`, `remove`, suspend/resume hooks, an `id_table`, embedded `device_driver`, and dynamic ID list.
- `struct pcmcia_device` is the per-function device object. It carries socket linkage, function number, resources, IRQ, config registers, CIS identity fields, device model object, and driver private state.
- Registration uses `pcmcia_register_driver()`, `pcmcia_unregister_driver()`, and the `module_pcmcia_driver()` helper.
- CIS helpers include `pcmcia_get_tuple()`, `pcmcia_loop_tuple()`, `pcmcia_get_mac_from_cis()`, and `pcmcia_parse_tuple()`.
- Resource/configuration helpers include `pcmcia_request_io()`, `pcmcia_request_irq()`, `pcmcia_enable_device()`, `pcmcia_request_window()`, `pcmcia_map_mem_page()`, and `pcmcia_disable_device()`.

## Control Flow
A PCMCIA function driver declares a `pcmcia_driver`, registers it, and receives matching `pcmcia_device` instances in `probe`. Probe typically inspects CIS data, loops candidate configurations with `pcmcia_loop_config()`, requests I/O or memory resources, requests IRQs, and finally calls `pcmcia_enable_device()`. Removal and error paths reverse those allocations through window release and `pcmcia_disable_device()`.

## Dependencies
The header depends on Linux device, interrupt, module-device-table, atomic, and PCMCIA socket definitions. It also relies on tuple and parse types from PCMCIA CIS headers brought in indirectly through `pcmcia/device_id.h` and `pcmcia/ss.h`.

## Integration Points
This is the main interface between legacy 16-bit PCMCIA client drivers and the socket/card-services core. It integrates with the driver model through embedded `struct device` and `struct device_driver`, with socket management through `struct pcmcia_socket`, and with network drivers through the MAC-from-CIS helper.

## Risks
Resource flags are compact bit fields and masks; mixing I/O and memory resource indexes can misconfigure cards. CIS tuple buffers returned by `pcmcia_get_tuple()` must be freed. The `_locked`, `_irq`, `_io`, and `_win` flags are internal state indicators and should not be casually altered by drivers. This header is guarded by `__KERNEL__`, so user-space assumptions about these structures are not stable.

## Test/Build Signals
Build coverage comes from compiling PCMCIA client drivers and the PCMCIA core with `CONFIG_PCMCIA`. Runtime signals include successful driver probe/remove, correct CIS tuple parsing, resource allocation logs, card insertion/removal behavior, and suspend/resume of configured cards.
