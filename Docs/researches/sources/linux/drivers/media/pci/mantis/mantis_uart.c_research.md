# Research: sources/linux/drivers/media/pci/mantis/mantis_uart.c

## Purpose
`mantis_uart.c` configures the Mantis UART receiver and converts remote-control UART bytes into RC scancodes.

## Important APIs/Data Structures
Exports are `mantis_uart_init` and `mantis_uart_exit`. Internal pieces include `struct mantis_uart_params`, `mantis_uart_setup`, `mantis_uart_work`, and `mantis_uart_read`. Board UART settings come from `mantis_hwconfig` fields `baud_rate`, `parity`, and `bytes`.

## Control Flow
Init prepares work, disables RX interrupts, writes parity and baud divisor, configures byte threshold, flushes RX FIFO, enables UART RX interrupts, unmasks `MANTIS_INT_IRQ1`, and schedules initial work. IRQ1 is masked in the top-level IRQ handler and `uart_work` drains FIFO data until empty or timeout, then unmasks IRQ1. Valid reads call `mantis_input_process`. Exit masks IRQ1, disables RX interrupt, and flushes work.

## Dependencies
It depends on Mantis registers/common state, Linux workqueues/spinlock-adjacent IRQ behavior, and `mantis_input.c` for RC delivery.

## Integration Points
`mantis_cards.c` starts UART after input registration. Board configs determine UART framing for each remote protocol.

## Risks
The 10 ms FIFO drain timeout and byte count assumptions can lose or corrupt remote input if hardware behavior differs. Error bits suppress scancode delivery.

## Test/Build Signals
Runtime signals are RX interrupt activity, RC key events, and no IRQ/work activity after `mantis_uart_exit`.
