# Research: sources/linux/drivers/tty/serial/men_z135_uart.c

## Purpose
This file implements the MEN 16z135 high-speed UART driver for MCB devices. It exposes up to twelve `ttyHSU` ports, manages large memory-mapped RX/TX FIFOs, handles modem and line-status interrupts, and provides module parameters for FIFO trigger and alignment behavior.

## Important APIs and Data Structures
`struct men_z135_port` contains a `uart_port`, MCB device pointer, requested memory resource, one-page RX bounce buffer, cached status register, private lock, and automatic flow-control state. Module parameters `txlvl`, `rxlvl`, `align`, and `rx_timeout` tune hardware thresholds. Main integration surfaces are `men_z135_ops`, `men_z135_driver`, `mcb_driver`, and MCB device ID `0x87`.

## Control Flow
MCB probe allocates the private port and RX page, assigns a line number, fills serial-core state, and calls `uart_add_one_port()`. `request_port()` requests MCB memory and maps it; config sets type and triggers that request. Startup requests a shared IRQ, enables RX, line-status, modem, and non-TX interrupts, configures TX/RX trigger levels, and optionally writes timeout. The interrupt handler destructively acknowledges IRQ IDs, then handles line status, RX data/timeout, TX space available, and modem status under the port lock. RX copies FIFO bytes from MMIO to the bounce page, acknowledges the copied count, inserts into the flip buffer, and pushes. TX copies linear kfifo data to TX RAM, acknowledges the byte count, and toggles TX-space IRQs based on remaining data.

## Dependencies
The driver depends on the MCB bus API, MMIO accessors, serial core, tty flip buffers, kfifo helpers, module parameters, shared IRQ handling, and the exported MCB namespace.

## Integration Points
The MCB driver registers with device ID `0x87`; serial-core operations expose `ttyHSU`. Hardware flow control is controlled through `CRTSCTS`, which toggles `MEN_Z135_MCR_RCFC` and disables modem status IRQs during automatic mode. Module parameters affect runtime FIFO IRQ thresholds and timeout programming.

## Risks
The global `line` counter is incremented on probe and decremented on remove, which can reuse lines incorrectly if removals are not last-in-first-out. `men_z135_set_termios()` ORs new LCR bits into the existing value without clearing previous word length, parity, or stop fields first. RX truncates above `MEN_Z135_FIFO_WATERMARK` to avoid TX FIFO overlap, so extreme RX fill can leave data behind for a later interrupt. `verify_port()` always returns `-EINVAL`, blocking user-specified serial_struct changes.

## Test and Build Signals
Build signals include `CONFIG_MCB` and this UART driver. Runtime signals include MCB memory request/mapping, IRQ delivery with destructive status acknowledgement, RX/TX FIFO transfers near trigger thresholds, module parameter effects, modem-status change callbacks, and clean removal freeing the RX page and mapped MCB memory.
