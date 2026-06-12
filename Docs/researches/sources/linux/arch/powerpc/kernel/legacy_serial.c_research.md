# Research: sources/linux/arch/powerpc/kernel/legacy_serial.c

## Purpose
Discovers and registers early/legacy 8250-compatible serial ports on PowerPC platforms by walking the device tree before the full serial and PCI subsystems are ready. It also chooses and initializes an early serial console that matches firmware stdout when possible.

## Important APIs/Data Structures
Core state lives in `legacy_serial_ports[]`, `legacy_serial_infos[]`, `legacy_serial_count`, and `legacy_serial_console`. Important helpers are `add_legacy_port`, bus-specific discovery helpers for SoC/ISA/PCI ports, `find_legacy_serial_ports`, `setup_legacy_serial_console`, `serial_dev_init`, and `check_legacy_serial_console`. `struct plat_serial8250_port` carries the eventual 8250 registration data, while `struct legacy_serial_info` keeps OF nodes, translated addresses, clock data, and early ioremap state.

## Control Flow
Early discovery begins in `find_legacy_serial_ports`, which resolves `stdout-path`, scans compatible SoC serial nodes, ISA/LPC serial nodes, and then PCI serial devices, appending or relocating discovered ports into the fixed-size arrays. If one matches firmware stdout, `setup_legacy_serial_console` maps it early and initializes `udbg` access so an early console can run before full driver probe. Later `ioremap_legacy_serial_console` replaces the early mapping with a normal one, `serial_dev_init` fixes IRQs and address spaces once interrupt maps and PHB I/O windows exist, and finally registers the `serial8250` platform device. `check_legacy_serial_console` runs at console init time to add the preferred `ttyS` console if the user did not specify one explicitly.

## Dependencies
Depends heavily on Open Firmware helpers, OF address and IRQ translation, 8250 serial core structures, PCI hose lookup, `udbg` early console services, and architecture-specific I/O models such as untranslated PIO, TSI bridges, and early ioremap. Configuration-sensitive code includes PCI support and optional Freescale 8250 IRQ handling quirks.

## Integration Points
This file is the bridge between firmware-described hardware and the generic 8250 driver. It interacts with OF chosen/stdout properties, PCI host bridge I/O space mapping, `udbg_uart_*` early console initialization, and platform device registration for `serial8250`.

## Risks
The fixed maximum of eight legacy ports means discovery order and replacement logic matter. Address translation is staged, so an incorrect early-vs-late interpretation of MMIO or PIO space can create a console that works only in one phase of boot. The code is also sensitive to incomplete DT descriptions, odd PCI UART layouts, and parent-node IRQ quirks.

## Test/Build Signals
Build signals include `device_initcall`, `console_initcall`, optional `CONFIG_PCI`, and `CONFIG_SERIAL_8250_CONSOLE` gating. Runtime signals are early boot serial output, a preferred `ttyS` console matching firmware stdout, and successful registration of the platform 8250 device. Typical failures are missing early console output, wrong UART selection, or serial ports that appear but do not receive interrupts after late fixups.
