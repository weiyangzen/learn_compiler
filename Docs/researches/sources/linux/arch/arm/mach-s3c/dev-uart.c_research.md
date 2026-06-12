# Research: sources/linux/arch/arm/mach-s3c/dev-uart.c

## Purpose
Provides the generic array of placeholder UART platform devices used by Samsung legacy board code.

## Important APIs/Data Structures
- `s3c24xx_uart_device0` through `s3c24xx_uart_device3` are minimalist `platform_device` stubs carrying only IDs.
- `s3c24xx_uart_src[]` points to the static source devices.
- `s3c24xx_uart_devs[]` is the mutable array later filled with the configured UART devices.

## Control Flow
No functions live here. The arrays are consumed by `init.c`, which copies resources/platform data into these device shells and then registers them.

## Dependencies
Depends on the shared declarations in `devs.h`.

## Integration Points
This file is part of the old Samsung ATAGS UART-registration path and is paired with `dev-uart-s3c64xx.c` and `init.c`.

## Risks
The devices are intentionally skeletal; missing later initialization elsewhere leaves unusable serial devices.

## Test/Build Signals
Correct UART device registration in legacy S3C boot paths is the practical validation.
