# Research: sources/linux/drivers/tty/serial/sunhv.c

## Purpose
This file implements the SUN4V hypervisor console serial driver. It exposes the hypervisor console as a UART device, supports interrupt-driven receive/transmit through hypervisor calls, and provides a console writer using either byte-at-a-time or page-buffered hypervisor APIs.

## Important APIs and Data Structures
The driver uses `struct uart_port` with `sunhv_pops`, the `sunhv_reg` UART driver, a single global `sunhv_port`, and `struct sunhv_ops` to switch between getchar/putchar and read/write hypervisor APIs. Important functions include `sunhv_interrupt()`, `receive_chars_getchar()`, `receive_chars_read()`, `transmit_chars_putchar()`, `transmit_chars_write()`, `hv_probe()`, `hv_remove()`, and console write helpers.

## Control Flow
Probe rejects invalid firmware IRQs, allocates the port, optionally registers a newer hypervisor API and page buffers, registers minors with `suncore`, matches the firmware console, adds the UART port, and requests the hypervisor console IRQ. The IRQ handler locks the port, drains RX through the selected ops, sends queued TX, unlocks, and pushes flip buffers. RX handles hypervisor break and hangup signals, toggles DCD, runs sysrq handling, and inserts normal characters. TX drains the UART xmit FIFO through hypervisor calls and wakes writers when below `WAKEUP_CHARS`. Console writes poll hypervisor calls, convert LF to CRLF, and use trylock during sysrq/oops.

## Dependencies
The file depends on SPARC SUN4V hypervisor APIs, IRQ affinity helpers, Open Firmware platform devices, Linux serial core, tty flip buffers, `suncore` minor/console helpers, and console infrastructure.

## Integration Points
The platform driver binds Open Firmware nodes named `console` with compatible `qcn`. It registers `ttyHV`, supports firmware console matching, and exports `sunhv_migrate_hvcons_irq()` so CPU migration code can move the hypervisor console IRQ.

## Risks
The driver uses global state for the single port, buffers, and hangup tracking. Hypervisor calls can return would-block or partial writes, so retry limits and FIFO advancement must stay aligned. Page-buffered mode depends on physical addresses for allocated pages. Receive paths handle unopened console state specially; changing that can break early console/sysrq handling. Break and hangup constants overlap with error-like return values and need careful interpretation.

## Test and Build Signals
Build coverage requires SUN4V/SPARC hypervisor support and serial core. Runtime signals include `ttyHV0` registration, functional console output in byte and paged modes, IRQ-driven input, sysrq/break handling, DCD transitions on hypervisor hangup events, and clean probe/remove resource unwinding.
