# Research: sources/linux/drivers/media/pci/mantis/mantis_uart.h

## Purpose
`mantis_uart.h` defines UART register offsets, bit masks, baud/parity enums, and lifecycle declarations for Mantis remote-control UART support.

## Important APIs/Data Structures
It defines `MANTIS_UART_CTL`, `MANTIS_UART_RXD`, `MANTIS_UART_BAUD`, `MANTIS_UART_STAT`, RX FIFO/error bits, `enum mantis_baud`, `enum mantis_parity`, and declarations for `mantis_uart_init` and `mantis_uart_exit`.

## Control Flow
The constants are used to configure UART framing during probe, handle RX threshold interrupts, drain FIFO data in workqueue context, and disable RX on removal.

## Dependencies
It forward-declares `struct mantis_pci` and is included by `mantis_common.h`, making UART enums available for board hardware configs.

## Integration Points
Board config files set baud/parity/byte count using these enums; `mantis_uart.c` implements the behavior; `mantis_cards.c` drives lifecycle.

## Risks
Enum values index local display arrays in `mantis_uart.c`, so adding values requires updating those arrays. Register bits are hardware-specific and unvalidated at compile time.

## Test/Build Signals
Build signal is successful config initialization across board files. Runtime signal is correctly decoded remote scancodes for each board-specific UART setting.
