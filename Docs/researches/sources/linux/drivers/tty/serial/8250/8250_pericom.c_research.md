# Research: sources/linux/drivers/tty/serial/8250/8250_pericom.c

## Purpose
This file is a dedicated PCI driver for Pericom PI7C9X795 UART devices and ACCES I/O serial boards based on those devices. It keeps these devices out of the generic PCI 8250 driver and provides Pericom-specific port counting, port offsets, and divisor programming.

## Important APIs/Data Structures
- `struct pericom8250` stores the mapped BAR pointer, number of successfully registered ports, and a flexible array of registered 8250 line numbers.
- `pericom_do_set_divisor()` overrides divisor programming to search sample counts from 16 down to 5, program the divisor latch, and write the Pericom sample-count adjustment register.
- `pericom8250_probe()` is the PCI probe entry point.
- `pericom8250_remove()` unregisters all lines recorded during probe.
- `pericom8250_pci_ids[]` matches Pericom PI7C9X7951/7952/7954/7958 devices and many ACCES I/O PCIe, mini-PCIe, RS-232, RS-422, and RS-485 product IDs.

## Control Flow
1. `module_pci_driver(pericom8250_pci_driver)` registers the PCI driver named `"8250_pericom"`.
2. Probe enables the device with `pcim_enable_device()`, computes the maximum possible port count from BAR 0 length divided by eight, and determines the expected port count from the vendor/device encoding.
3. Probe allocates `struct pericom8250` with enough line slots for the expected port count.
4. BAR 0 is mapped with `pcim_iomap()`.
5. A reusable `uart_8250_port` template is initialized with device pointer, IRQ, private data, `UPIO_PORT`, a `921600 * 16` clock, skip-test/autoconf/share-IRQ flags, and the custom divisor callback.
6. Probe iterates through expected ports, bounded by BAR capacity. Most ports use `i * 0x8`; the fourth port on four-port layouts uses offset `0x38`.
7. Each configured port is registered through `serial8250_register_8250_port()`. Registration failure stops the loop, and the number of successful ports is recorded.
8. Remove walks `pericom->line[]` and unregisters each registered port.

## Dependencies
- Linux PCI core for ID matching, device enablement, resource length, resource start, and managed BAR mapping.
- Shared 8250 core for port registration, unregistration, divisor latch writes, and serial register access helpers.
- Kernel overflow helpers for `struct_size()` allocation.
- No local `8250_pcilib` dependency is used; this driver fills port I/O fields directly.

## Integration Points
- Hardware binding is through `pericom8250_pci_ids[]`.
- The generic PCI driver explicitly blacklists Pericom and ACCES I/O vendor IDs when the Pericom-specific driver is configured, so ownership is coordinated between the two drivers.
- Runtime serial integration is through `serial8250_register_8250_port()`.
- `uart.port.private_data` points at the driver-private structure, allowing the port to retain device context if callbacks need it.
- The custom divisor callback integrates hardware-specific baud programming into the otherwise standard 8250 port.

## Risks
- Port count is inferred from vendor/device ID bit patterns. New ACCES I/O IDs that do not follow the existing encoding may expose the wrong number of ports.
- The special fourth-port offset `0x38` applies only to four-port layouts; applying or omitting it incorrectly would register a port at the wrong register block.
- The driver sets `UPIO_PORT` while also mapping BAR 0 with `pcim_iomap()`. The registered 8250 port uses `iobase`, so this depends on the BAR being suitable for port I/O.
- `pericom_do_set_divisor()` accepts baud rates only when it can find a divisor within roughly two percent; unsupported rates leave the previous divisor unchanged.
- If a registration fails after earlier ports succeeded, probe still returns success with a partial port set. That may be intentional, but users could see fewer tty devices than the hardware nominally provides.

## Test/Build Signals
- Build signal: the file is self-contained around PCI and 8250 APIs and declares `MODULE_DEVICE_TABLE(pci, pericom8250_pci_ids)`.
- Runtime probe signal: expected logs include per-port setup at BAR 0 offsets and nonnegative line numbers from `serial8250_register_8250_port()`.
- Runtime capacity signal: the registration loop is capped by `pci_resource_len(pdev, 0) >> 3`, so devices with short BARs should register only ports that fit.
- Runtime baud signal: high-speed and nonstandard baud rates should validate `pericom_do_set_divisor()` behavior, especially the sample-count register written at offset `2` while DLAB is set.
