# Research: sources/linux/drivers/media/pci/mantis/mantis_input.h

## Purpose
`mantis_input.h` declares the remote-control input lifecycle and scancode ingestion functions for Mantis devices.

## Important APIs/Data Structures
The API consists of `mantis_input_init`, `mantis_input_exit`, and `mantis_input_process`, all taking `struct mantis_pci *` except `mantis_input_process`, which also receives an integer scancode.

## Control Flow
Probe initializes input before UART startup, UART work calls `mantis_input_process` for validated scancodes, and removal exits input after UART is stopped.

## Dependencies
It depends on shared Mantis state and the RC core implementation included by `mantis_input.c`.

## Integration Points
The header is used by `mantis_cards.c` for lifecycle management and `mantis_uart.c` for event delivery.

## Risks
The header does not document valid scancode widths; that contract is implicit in the board UART `bytes` setting and `mantis_uart_read`.

## Test/Build Signals
Compile-time signal is successful linkage to `mantis_input.c`; runtime signal is proper RC event generation and clean unregister on removal.
