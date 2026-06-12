# Research: sources/linux/drivers/tty/serial/8250/serial_cs.c

## Purpose
This file is the PCMCIA/CardBus-era serial/modem adapter glue for the 8250 driver. It detects supported PCMCIA serial devices, applies card-specific quirks, requests PCMCIA I/O windows and IRQs, registers one or more 8250 ports, handles suspend/resume, and declares the broad PCMCIA ID and firmware tables needed for old combo cards.

## Important APIs And Data Structures
- `do_sound` and `buggy_uart` are module parameters controlling speaker enablement and relaxed UART probing.
- `struct serial_quirk` records manufacturer/product IDs, multiport behavior, and optional config/setup/wakeup/post hooks.
- `struct serial_info` tracks the PCMCIA device, number of registered ports, multiport state, IDs, OXCF950 control port, registered line numbers, and matched quirk.
- Quirk hooks adjust baud clock, IBM config registers, Nokia multiport handling, Socket ESR enablement, and OXSEMI/Possio wakeup sequences.
- `setup_serial()` fills a `struct uart_8250_port` with I/O base, IRQ, shared IRQ/skip-test flags, default clock, device pointer, optional quirk setup, and registers it via `serial8250_register_8250_port()`.
- `serial_ids[]` is the large PCMCIA match table, including explicit CIS firmware references.

## Control Flow
`serial_probe()` allocates `serial_info`, sets PCMCIA config flags, optionally enables speaker support, and calls `serial_config()`. `serial_config()` determines multifunction/multiport state, matches quirks, optionally inspects CIS resource shapes, applies forced multiport settings, and chooses one of three setup paths: `pfc_config()` for pseudo-function cards, `multi_config()` for multiport cards, or `simple_config()` for ordinary cards.

The simple and multi config paths use `pcmcia_loop_config()` callbacks to find usable I/O windows, request 8-bit I/O resources, apply config quirks, enable the device, and call `setup_serial()` for each discovered UART. OXSEMI and Possio cards get special handling because part of the I/O window is a control area rather than another UART.

Remove/detach unregister every registered 8250 line and disables the PCMCIA device unless this function is a slave. Suspend/resume iterate registered lines through `serial8250_suspend_port()` and `serial8250_resume_port()`, then rerun wakeup quirks on resume.

## Dependencies
- PCMCIA core APIs and CIS identifiers from `<pcmcia/...>` headers.
- Generic 8250 registration and suspend/resume helpers from `8250.h`.
- I/O port access through `outb()` and PCMCIA I/O resource APIs.
- `CONFIG_SERIAL_8250_CS`, which depends on `PCMCIA`, `SERIAL_8250`, and `HAS_IOPORT`.

## Integration Points
- Registers as `struct pcmcia_driver serial_cs_driver` via `module_pcmcia_driver()`.
- Each successfully configured PCMCIA UART becomes a normal 8250 ttyS line managed by the shared core.
- The module declares firmware blobs such as `cis/PCMLM28.cis`, `cis/DP83903.cis`, Sierra Wireless CIS files, and COMpad/RS-COM CIS files for devices needing replacement CIS data.
- The quirk table bridges card database knowledge into 8250 registration by changing clocks, resource choices, and wakeup sequences.

## Risks
- The large device ID table and quirk list are maintenance-heavy; overly broad IDs can bind non-serial functions or miss cards needing special setup.
- Several comments note imperfect ordering, such as post-init quirks happening after port registration and OXCF950 wakeup ideally happening earlier.
- Multiport detection relies on CIS resource sizes and assumptions about 8-byte UART windows; bad CIS data can create wrong port counts or offsets.
- The `buggy_uart` parameter skips strict tests and can register nonfunctional ports.
- OXSEMI/Possio wakeup sequences use hard-coded delays and unrequested control-port I/O.

## Test/Build Signals
- Build signal: controlled by `CONFIG_SERIAL_8250_CS`; module name is `serial_cs`.
- Runtime signal: probe logs the manufacturer/product IDs, PFC state, multiport count, and quirk pointer before choosing a config path.
- Runtime signal: each registered port should have a valid 8250 line in `info->line[]`, and failures should call `serial_remove()` to unregister partial state.
- Runtime signal: suspend/resume should preserve registered lines and rerun wakeup quirks where required.
- Runtime signal: cards requiring listed CIS firmware should request the declared firmware names.
