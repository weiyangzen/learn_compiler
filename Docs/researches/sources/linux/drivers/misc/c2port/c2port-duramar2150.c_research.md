# Research: sources/linux/drivers/misc/c2port/c2port-duramar2150.c

## Purpose
Implements the board-specific C2 port adapter for the Eurotech Duramar 2150 onboard microcontroller using fixed x86 I/O ports.

## Important APIs/Data Structures
Defines `DATA_PORT` 0x325, `DIR_PORT` 0x326, and line bits `C2D`/`C2CK`. Implements a `struct c2port_ops` with `access`, `c2d_dir`, `c2d_get`, `c2d_set`, `c2ck_set`, `block_size = 512`, and `blocks_num = 30`. Module entry/exit functions are `duramar2150_c2port_init` and `duramar2150_c2port_exit`.

## Control Flow
Module init requests the two I/O ports, then registers a C2 device named `uc` with the generic C2 core. The ops manipulate port direction and data registers under `update_lock`: access on configures both C2D and C2CK as outputs, access off makes them inputs/high impedance, C2D direction toggles only the data bit, and set/get operations read or write the data port. Exit disables access, unregisters the C2 device, and releases the I/O region.

## Dependencies
Depends on x86-style `inb`/`outb`, I/O port resource management, mutexes, module init/exit, and `<linux/c2port.h>` for the core registration API and operation contract.

## Integration Points
Registers into `core.c` through `c2port_device_register`, exposing the generic `/sys/class/c2port/c2portN` sysfs interface backed by Duramar-specific GPIO/I/O operations.

## Risks
The fixed I/O ports are board-specific; loading on the wrong x86 system could conflict if resource ownership is incorrect. C2 timing is handled in the generic core, but port updates must remain serialized through the mutex to avoid corrupting direction/data bits.

## Test/Build Signals
Build is controlled by `CONFIG_C2PORT_DURAMAR_2150`. Runtime signals include successful `request_region`, a `c2port` class device named `uc`, correct flash size of 15360 bytes, and clean unregister/release on module removal.
