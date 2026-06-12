# Research: sources/linux/arch/m68k/include/asm/m527xsim.h

## Purpose
Supplies register and IRQ definitions for the ColdFire 5270/5271 family, with conditional support for M5271 and M5275 memory-controller and peripheral differences.

## Important APIs/Data Structures
- Defines dual interrupt-controller bases, vector bases, IRQ numbers for UART/I2C/QSPI/FEC/PIT, and alternate second-controller IRQs for dual-FEC parts.
- Publishes SDRAM, DMA, UART, FEC, QSPI, GPIO, timer, and I2C register bases, with configuration-specific sections for `CONFIG_M5271` and `CONFIG_M5275`.

## Control Flow
- Preprocessor guards select the correct register model for the configured chip variant.
- Runtime consumers use the resulting constants to program controller state and connect interrupt handlers.

## Dependencies
- Includes `asm/m52xxacr.h`.
- Controlled by `CONFIG_M5271` and `CONFIG_M5275`.

## Integration Points
- Shared by interrupt, timer, UART, Ethernet, GPIO, and memory-controller code for M527x-class hardware.
- FEC dual-instance setups depend on the dual-vector layout being consistent with driver expectations.

## Risks
- The file spans multiple closely related variants; wrong config selection can produce valid-looking but incorrect addresses.
- Mixed use of first- and second-controller vector bases raises the cost of IRQ-debugging when routing is wrong.

## Test/Build Signals
- Build signal is correct compilation for each targeted variant.
- Runtime checks should include single- and dual-FEC interrupt delivery, UART bring-up, and any variant-specific SDRAM setup paths.
