# Research: sources/linux/arch/m68k/include/asm/mcfuart.h

## Purpose
Declares UART register layout and serial constants.

## Important APIs/Data Structures
- Types: `struct mcf_platform_uart`
- Constants/macros: `mcfuart_h`, `MCFUART_UMR`, `MCFUART_USR`, `MCFUART_UCSR`, `MCFUART_UCR`, `MCFUART_URB`, `MCFUART_UTB`, `MCFUART_UIPCR`, `MCFUART_UACR`, `MCFUART_UISR`

## Control Flow
The header first pulls in `linux/serial_core.h`, `linux/platform_device.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `linux/serial_core.h`, `linux/platform_device.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
