# Research: sources/linux/drivers/tty/serial/icom.c

## Purpose
This file implements the IBM iSeries ICOM PCI serial adapter driver. It registers a `uart_driver` named `icom`, discovers IBM PCI devices, loads adapter firmware, allocates coherent DMA areas for port status and data buffers, and exposes active hardware ports as serial-core UART ports named `ttyA`.

## Important APIs and Data Structures
The central objects are `struct icom_adapter`, which tracks one PCI adapter and up to four `struct icom_port` entries, and `struct icom_port`, which embeds `struct uart_port` plus firmware DRAM pointers, interrupt registers, cable state, and coherent DMA buffers. `struct statusArea` and related transmit/receive descriptors are shared with the adapter firmware. The serial-core surface is `icom_ops`, with callbacks for startup, shutdown, transmit control, modem control, break, and termios changes. Module metadata declares firmware requirements for `icom_call_setup.bin`, `icom_res_dce.bin`, and `icom_asc.bin`.

## Control Flow
Module init registers the UART driver and PCI driver. `icom_probe()` enables the PCI device, requests regions, maps BAR0, initializes adapter port topology, requests the shared IRQ, allocates per-port DMA memory, then calls `uart_add_one_port()` for each active port. Opening a port increments the adapter kref and calls `icom_startup()`, which validates or reloads firmware/cable state and unmasks port interrupts. `load_code()` stops the onboard processor, clears DRAM, writes firmware into adapter memory, starts the processor, starts a personality-code download, and records the cable ID. Transmit paths copy bytes from the TTY xmit FIFO into a coherent transmit buffer, mark the transmit status descriptor ready, and poke firmware command registers. Receive interrupts walk completed receive descriptors, insert data and error flags into the TTY flip buffer, reset descriptors, and advance the receive ring. Removal drops the adapter kref; final release removes UART ports, drops modem lines, stops processors, frees coherent memory, releases IRQ/regions, and unmaps I/O.

## Dependencies
The file depends on PCI core, serial core, TTY flip buffers, coherent DMA allocation, firmware loading, krefs, Linux endian helpers, and IBM PCI IDs. It also depends on adapter firmware behavior and register layouts encoded by `struct icom_regs` and `struct func_dram`.

## Integration Points
It integrates upward through serial core as `ttyA` devices and downward through PCI BAR registers, firmware DRAM, interrupts, and DMA descriptors. `uart_add_one_port()`, `uart_remove_one_port()`, `uart_handle_dcd_change()`, `uart_handle_cts_change()`, `uart_update_timeout()`, and the TTY flip-buffer APIs are the main kernel interfaces.

## Risks
Firmware availability is a hard runtime dependency. Port topology differs between adapter generations, so incorrect port status or register offset handling can address inactive hardware. Interrupt handling assumes valid active ports for several adapter paths. `check_modem_status()` uses a static previous-status byte shared across ports, which can conflate modem deltas between ports. DMA descriptor ownership and little-endian status fields must remain consistent with firmware expectations. Error unwinding after partial port memory allocation logs failures but continues probing active ports, so degraded hardware may still register.

## Test and Build Signals
Build coverage requires `CONFIG_SERIAL_ICOM`, PCI, serial core, DMA, and firmware class APIs. Runtime signals include successful firmware requests, `Device added` logs for each active port, correct cable-ID detection, IRQ-driven RX/TX progress, termios changes updating firmware config registers, clean close/removal with DTR/RTS dropped, and no DMA allocation or firmware validation errors.
