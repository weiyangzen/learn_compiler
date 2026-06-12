# Research: sources/linux/drivers/tty/serial/8250/8250_platform.c

## Purpose
This file implements the universal and legacy platform driver for 8250/16550-compatible serial ports. It initializes built-in ISA-style ports, registers the global UART driver, registers PNP probing, creates the legacy `serial8250` platform device, and handles platform-data or ACPI-described 16550A ports.

## Important APIs/Data Structures
- `share_irqs` is a module parameter controlling whether platform/ISA ports request shared IRQs.
- `nr_uarts` is a module parameter and runtime limit for the number of 8250 UARTs.
- `old_serial_port[]` is populated by `SERIAL_PORT_DFNS` from architecture serial definitions.
- `serial8250_isa_config` is an optional configurator callback set through exported `serial8250_set_isa_configurator()`.
- `serial8250_isa_init_ports()` and `__serial8250_isa_init_ports()` initialize baseline ISA port slots and apply architecture data.
- `serial8250_probe_acpi()` builds a port from ACPI/platform resources and firmware properties.
- `serial8250_probe_platform()` registers ports from `struct plat_serial8250_port` platform data.
- `serial8250_isa_driver` is the platform driver for `"serial8250"` devices.
- `serial8250_isa_devs` is the legacy platform device covering ISA-compatible built-in ports.

## Control Flow
1. `module_init(serial8250_init)` begins driver initialization.
2. Initialization rejects `nr_uarts == 0`, initializes ISA ports once, prints the configured port count and IRQ-sharing mode, and registers the global UART driver.
3. It registers the PNP driver by calling `serial8250_pnp_init()`.
4. It allocates and adds the legacy `"serial8250"` platform device with `PLAT8250_DEV_LEGACY`.
5. It registers preconfigured ISA ports against that device through `serial8250_register_ports()`.
6. It registers the platform driver `serial8250_isa_driver`.
7. Platform probe first consumes platform data if present. Without platform data, ACPI companion devices are probed by `serial8250_probe_acpi()`. Devices with neither path are ignored.
8. Platform-data probing copies each `plat_serial8250_port` field into a temporary `uart_8250_port` and registers it.
9. ACPI probing reads the first memory or I/O resource, sets default 16550A properties, reads firmware port properties, tolerates missing IRQ by polling, and registers one port.
10. Remove, suspend, and resume scan registered 8250 ports and operate only on ports whose `port.dev` matches the platform device.
11. `module_exit(serial8250_exit)` unregisters the platform driver/device, exits PNP probing, and unregisters the UART driver.

## Dependencies
- Shared 8250 core and serial core through `serial8250_setup_port()`, `serial8250_get_port()`, `serial8250_register_ports()`, `serial8250_register_8250_port()`, `serial8250_unregister_port()`, `serial8250_suspend_port()`, `serial8250_resume_port()`, and `uart_register_driver()`.
- Platform bus APIs for platform device allocation, registration, probe, remove, suspend, and resume.
- ACPI and firmware property helpers for resource and port-property discovery.
- Architecture serial definitions from `<asm/serial.h>`.
- PNP support through `serial8250_pnp_init()` and `serial8250_pnp_exit()`, which are implemented in `8250_pnp.c`.
- SPARC-specific minor registration is selected when `CONFIG_SPARC` is enabled.

## Integration Points
- The global tty driver registration publishes the 8250 UART driver before platform and PNP ports are registered.
- Legacy ISA ports integrate through the synthetic `serial8250` platform device and architecture-supplied `old_serial_port[]`.
- ACPI integration is currently represented by the `"RSCV0003"` compatible ACPI ID for a RISC-V generic 16550A UART.
- Board files or platform code can pass `struct plat_serial8250_port` arrays as platform data.
- Other code can install an ISA configurator with `serial8250_set_isa_configurator()`.
- PNP probing is initialized and torn down as part of the platform driver's module lifecycle, linking this file with `8250_pnp.c`.

## Risks
- `nr_uarts` is clamped to `UART_NR` during ISA initialization, so users expecting more runtime ports than the compiled maximum will silently receive the compiled cap.
- Shared IRQs are controlled globally through `share_irqs`; enabling them can be unsafe for edge-triggered interrupt lines as noted by the file comment.
- Platform-data probing reuses one allocated `uart_8250_port` object in a loop, relying on registration to copy the needed data. Any future registration semantic change could make that reuse fragile.
- ACPI probing currently handles only standard ACPI-discovered serial devices and explicitly notes that DT-style discovery is not supported in this path.
- Remove, suspend, and resume scan global port arrays by device pointer, so stale `port.dev` associations could cause missed cleanup or unintended operations.
- Initialization has several staged failure exits; changes must keep UART-driver, PNP-driver, platform-device, and platform-driver teardown in reverse order.

## Test/Build Signals
- Build signal: module parameters `share_irqs` and `nr_uarts`, `MODULE_ALIAS_CHARDEV_MAJOR(TTY_MAJOR)`, and the platform driver declaration should compile with the selected architecture serial definitions.
- Runtime init signal: successful load prints the number of ports and IRQ sharing state, registers the UART driver, initializes PNP, and creates the legacy platform device.
- Runtime ACPI signal: an ACPI device with a valid memory or I/O resource and optional IRQ should register one 16550A port; missing IRQ should fall back to polling rather than failing.
- Runtime platform-data signal: each nonzero-flags `plat_serial8250_port` entry should attempt registration and log an error if registration fails.
- Runtime exit signal: unload should unregister platform driver/device, PNP driver, and UART driver without leaving registered lines attached to the legacy device.
