# Research: sources/linux/arch/arm/mach-s3c/dev-uart-s3c64xx.c

## Purpose
Defines the S3C64XX-specific UART resource tables used by legacy Samsung serial-device registration.

## Important APIs/Data Structures
- Resource arrays `s3c64xx_uart0_resource` through `s3c64xx_uart3_resource` describe MMIO and IRQ assignments for the four UARTs.
- `s3c64xx_uart_resources[]` packages those arrays into `struct s3c24xx_uart_resources` entries for generic UART setup code.

## Control Flow
This file has no functions. Higher-level init code in `init.c` and legacy machine setup consumes the resource table to populate platform-device resources for each UART.

## Dependencies
Depends on local map/IRQ headers and the common UART resource structure from `devs.h`.

## Integration Points
Acts as the SoC-specific resource source used by `s3c24xx_init_uartdevs()` during ATAGS-based boot.

## Risks
Any resource mismatch directly misconfigures serial ports, which often removes the primary debug console.

## Test/Build Signals
Compile-time linkage plus correct serial-port registration and console operation on S3C64XX hardware are the main signals.
