# Research: sources/linux/arch/m68k/include/asm/mcfgpio.h

## Purpose
Defines GPIO register definitions.

## Important APIs/Data Structures
- Call surface: `__mcfgpio_get_value`, `__mcfgpio_set_value`, `__mcfgpio_direction_input`, `__mcfgpio_direction_output`, `__mcfgpio_request`, `__mcfgpio_free`
- Constants/macros: `mcfgpio_h`, `MCFGPIO_PORTTYPE`, `MCFGPIO_PORTSIZE`, `mcfgpio_read`, `mcfgpio_write`, `mcfgpio_bit`, `mcfgpio_port`, `MCFGPIO_SCR_START`, `MCFGPIO_SETR_PORT`, `MCFGPIO_CLRR_PORT`

## Control Flow
The header first pulls in `linux/gpio.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `__mcfgpio_get_value`, `__mcfgpio_set_value`, `__mcfgpio_direction_input`, `__mcfgpio_direction_output`, `__mcfgpio_request`.

## Dependencies
- Direct includes: `linux/gpio.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
