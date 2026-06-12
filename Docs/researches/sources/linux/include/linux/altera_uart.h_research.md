# Research: sources/linux/include/linux/altera_uart.h

## Purpose
This header defines platform data for Altera UART devices.

## Important APIs/Data Structures
`struct altera_uart_platform_uart` carries physical register base, IRQ, UART clock rate, and bus shift/address stride.

## Control Flow
Platform code supplies the structure to the UART driver, which uses the clock and bus shift to program baud rates and locate registers.

## Dependencies
It depends only on basic C integer types.

## Integration Points
Board files or platform-device setup code and the Altera UART driver use this shared structure.

## Risks
Wrong `uartclk` breaks baud calculation, and wrong `bus_shift` maps registers incorrectly.

## Test/Build Signals
Signals include UART driver probe, console/TTY operation, interrupt handling, and baud-rate correctness on Altera platforms.
