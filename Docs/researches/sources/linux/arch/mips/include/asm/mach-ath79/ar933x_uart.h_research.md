# Research: sources/linux/arch/mips/include/asm/mach-ath79/ar933x_uart.h

## Purpose
This header describes the compact AR933X UART register block. It gives offsets, FIFO/register sizes, field masks, parity/interface selections, clock divisor fields, and interrupt bit assignments needed by a UART driver or early console code.

## Important APIs/Data Structures
The exposed API is entirely macro-based. Key definitions are the register offsets (`AR933X_UART_*_REG`), transmit/receive data masks, control/status bits in `AR933X_UART_CS_*`, baud generator fields in `AR933X_UART_CLOCK_*`, and the interrupt bitmap `AR933X_UART_INT_*` plus `AR933X_UART_INT_ALLINTS`.

## Control Flow
Typical use is: map the UART base, program clock scale/step, configure parity/interface mode/flow control in the CS register, then drive TX/RX and interrupt enable registers. Status bits like `TX_READY`, `RX_BUSY`, and break/error interrupts determine the driver’s read/write and ISR paths.

## Dependencies
The header assumes `BIT()` is available via includers even though it does not include `<linux/bitops.h>` itself. It otherwise has no struct dependencies and fits low-level serial code that already has MMIO access helpers.

## Integration Points
It integrates with ATH79 address definitions from `ar71xx_regs.h`, with serial core code that consumes interrupt/status bits, and with clock setup code that computes `CLOCK_SCALE` and `CLOCK_STEP` values. Early boot console setup is another likely consumer because the register block is small and self-contained.

## Risks
The duplicated `AR933X_UART_CLOCK_STEP_M` definition suggests maintenance drift, though the value is identical. The larger runtime risk is misprogramming clock divisors or interface mode, which would produce subtle baud mismatch or broken modem-control behavior rather than obvious compile errors.

## Test/Build Signals
Build success depends on `BIT()` and the macros being consumed by a driver that matches this register layout. Runtime signals are working console output, correct interrupt delivery for RX/TX/error conditions, and valid baud generation across the supported clock tree.
