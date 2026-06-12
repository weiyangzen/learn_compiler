# Research: sources/linux/arch/m68k/include/asm/m528xsim.h

## Purpose
Defines the ColdFire 5280/5282 integration block layout, with extensive GPIO, interrupt, timer, QADC, GPT, and peripheral base information.

## Important APIs/Data Structures
- Exposes interrupt-controller offsets and Linux IRQ mappings for UART, I2C, QSPI, FEC, and PIT.
- Defines SDRAM, DMA, UART, FEC, QSPI, large GPIO register banks, pin-assignment registers, PIT bases, edge-port registers, QADC registers, GPT port registers, reset control, and I2C bases.
- Summarizes generic GPIO capabilities with `MCFGPIO_PIN_MAX`, `MCFGPIO_IRQ_MAX`, and `MCFGPIO_IRQ_VECBASE`.

## Control Flow
- No executable code; platform support consumes the constants to drive SoC initialization and pin multiplexing.
- The interrupt model assumes vector base 64 with controller registers at IPSBAR-relative addresses.

## Dependencies
- Includes `asm/m52xxacr.h`.

## Integration Points
- Central header for M528x board support, GPIO frameworks, serial drivers, Ethernet, timers, and ADC/GPT-related code.
- Pin-mux and GPIO users depend on the many per-port register definitions being exact.

## Risks
- This is a high-surface-area register map; mistakes in any of the numerous GPIO or mux offsets can break unrelated devices.
- The mix of generic GPIO aliases and per-port registers can obscure which API is safe for a given pin block.

## Test/Build Signals
- Build signal is successful M528x platform compilation with GPIO and peripheral drivers enabled.
- Runtime validation should cover interrupt routing, UART/FEC/I2C/QSPI access, and representative GPIO and mux operations.
