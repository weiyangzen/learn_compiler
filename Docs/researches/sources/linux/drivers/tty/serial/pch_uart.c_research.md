# Research: sources/linux/drivers/tty/serial/pch_uart.c

## Purpose

`pch_uart.c` implements the Intel EG20T and LAPIS/ROHM PCH UART PCI driver. It exposes PCI UART functions through Linux serial core, supports several board-specific port layouts, optional DMA bookkeeping, debugfs register inspection, console support, polling support, PCI suspend/resume, and module parameters for default baud and UART clock override.

## Important APIs and Data Structures

`struct eg20t_port` is the central state object. It embeds `struct uart_port` and stores PCI resources, FIFO size, UART clock, trigger configuration, cached FCR/MCR/MSR state, RX page buffer, optional DMA channel/descriptors/scatterlists, IRQ name, and port type. `struct pch_uart_driver_data` maps PCI ids to a port type and line number.

The register definitions mirror 16550-style UART registers plus PCH-specific FIFO, interrupt, and baud-control fields. The file defines HAL-style helpers for interrupts, FIFO control, modem control, and baud setup. `pch_uart_ops` is the serial-core operation table. `pch_uart_driver` registers tty devices as `ttyPCH` with up to `PCH_UART_NR` ports.

## Control Flow

Module initialization registers the UART driver first, then the PCI driver. `pch_uart_pci_probe()` enables the PCI function and calls `pch_uart_init_port()`. Port initialization allocates `struct eg20t_port`, allocates a receive page, enables MSI, sets PCI bus mastering, derives resource addresses, chooses FIFO size from port type, fills `struct uart_port`, stores console lookup state when enabled, calls `uart_add_one_port()`, and creates a debugfs register file.

The serial-core startup path maps resources, configures UART state, requests interrupts, and enables RX/TX/modem/line-status interrupt sources. Interrupt handling decodes the interrupt identification register and dispatches receive, receive-error, receive-timeout, transmit, modem-status, and line-status paths. RX data is pushed to tty flip buffers with error accounting; TX drains the tty transmit FIFO and manages THRE interrupt enablement.

Termios setup computes baud from the selected UART clock, programs divisor and line-control state, updates timeout, sets FIFO/trigger policy, and configures flow control. Console and polling paths save interrupt enable state, disable UART interrupts, poll transmitter readiness, write bytes, and restore IER.

## Dependencies

This file depends on PCI, MSI, serial core, tty flip buffers, debugfs, DMA engine and PCH DMA structures, DMI, OF clock-frequency override, console support, NMI watchdog touching in busy waits, and standard UART register definitions.

Build-time branches include `CONFIG_SERIAL_PCH_UART_CONSOLE` and `CONFIG_CONSOLE_POLL`. The device table binds Intel vendor id entries and ROHM/LAPIS entries for EG20T, ML7213, ML7223, and ML7831 style devices.

## Integration Points

PCI matching uses `pch_uart_pci_id[]`, with `driver_data` indexing board-specific line/type metadata. `pch_uart_pci_driver` handles probe/remove and SIMPLE_DEV_PM_OPS suspend/resume. `pch_uart_driver` integrates with serial core and optional `pch_console` integrates with console core.

Debugfs integration creates `uart%d_regs` entries per port. Device tree can provide `clock-frequency` on the PCI device node to override `user_uartclk`; module parameters `default_baud` and `user_uartclk` also influence console and termios behavior.

## Risks

The driver has multiple resource lifetimes: PCI enablement, MSI, RX page allocation, debugfs file, UART registration, and optional console global pointers. Cleanup must stay ordered to avoid stale console or debugfs references. Port type controls FIFO size and behavior, so incorrect `driver_data` mapping can cause bad trigger programming.

Interrupt decoding and IER masking are central to correctness. Lost THRE handling can stall transmission, while incorrect receive-error handling can drop status bits. Console paths busy-wait with interrupts disabled and must restore IER even during oops/polling paths. The UART clock can come from board tables, DMI, module parameter, or OF override, creating risk of incorrect baud if the source is wrong.

## Test and Build Signals

Build coverage should include the PCI driver, optional console, optional poll console, debugfs, and DMA-enabled configurations. Static checks should verify all PCI ids map to valid `drv_dat` entries and line numbers less than `PCH_UART_NR`.

Runtime validation should cover PCI probe/remove, MSI interrupt delivery, RX/TX interrupts, modem-status changes, line-status errors, termios baud changes with and without `user_uartclk`, console setup using `default_baud`, suspend/resume via `uart_suspend_port()` and `uart_resume_port()`, debugfs register reads, and failure cleanup after allocation or `uart_add_one_port()` errors.
