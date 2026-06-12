# Research: sources/linux/drivers/tty/serial/8250/8250_men_mcb.c

## Purpose

`8250_men_mcb.c` registers MEN MCB UART IP cores with the common 8250 core. It supports Z025, Z057, and Z125 cores, including dynamic discovery of which UART subports are implemented on multi-port cores.

## Important APIs and Data Structures

`struct serial_8250_men_mcb_data` stores the number of ports, registered line numbers, and per-port register offsets. `men_lookup_uartclk()` derives board-dependent UART clock rates from the MCB bus name.

Discovery helpers include `read_uarts_available_from_register()`, `read_serial_data()`, and `init_serial_data()`. Driver entry points are `serial_8250_men_mcb_probe()` and `serial_8250_men_mcb_remove()`.

## Control Flow

Probe obtains the MCB memory resource, allocates private data, initializes serial data based on the MCB device ID, stores driver data, then loops over discovered ports. For each port it fills a `uart_8250_port` with skip-test/share-IRQ/autoconf/ioremap flags, `UPIO_MEM`, board-derived `uartclk`, MCB IRQ, and mapbase at resource start plus the discovered offset. It registers each port and stores the returned line.

For Z125, initialization exposes a single port at offset zero. For Z025/Z057, the driver maps a global register at offset `0x40`, reads availability bits, translates them into per-UART offsets, and counts implemented ports.

Remove iterates stored lines and unregisters each port.

## Dependencies

The driver depends on the MCB bus API, memory resource mapping, common 8250 registration, and board-name conventions for clock-rate lookup. It imports the `MCB` namespace.

## Integration Points

The module registers an `mcb_driver` named `8250_men_mcb` with IDs for MEN UART IP cores. Each discovered subport is integrated into the 8250 TTY layer.

## Risks

`read_serial_data()` returns `-EINVAL` for any loop iteration where the current bit is not set, so sparse availability masks may fail rather than simply skipping absent UARTs. Probe does not unwind previously registered ports if registration of a later port fails.

Clock selection is based on string matching against `mdev->bus->name`; unknown boards use a default and may produce incorrect baud rates. The availability register is mapped through manual request/ioremap/release rather than devm helpers, so all failure paths must balance resources.

## Test and Build Signals

Build signals include `MODULE_DEVICE_TABLE(mcb, ...)` and `MODULE_IMPORT_NS("MCB")`. Runtime validation includes Z125 single-port registration, Z025/Z057 multi-port discovery, correct clocks on known board names, sparse availability mask behavior, and remove/unbind after partial and full registration.
