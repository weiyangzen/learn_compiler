# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_uart.h

## Purpose
This header declares the registration hook for BCM63xx UART devices.

## Important APIs/Data Structures
The only API is `bcm63xx_uart_register(unsigned int id)`.

## Control Flow
Platform code calls the function with a UART instance ID, and the implementation registers the corresponding UART device if the current CPU exposes that port.

## Dependencies
The header is self-contained but depends on the CPU/IO/IRQ tables in the wider BCM63xx machine layer for its implementation.

## Integration Points
It integrates board setup with serial-device registration and complements the generic address helpers in `bcm63xx_io.h`.

## Risks
The plain integer `id` assumes a shared convention for UART numbering. Invalid IDs are a runtime concern, not a type-checked one.

## Test/Build Signals
Build signals are limited to symbol visibility. Runtime validation is successful registration of the intended UART instance and a working serial console or TTY device.
