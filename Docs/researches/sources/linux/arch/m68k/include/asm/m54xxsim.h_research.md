# Research: sources/linux/arch/m68k/include/asm/m54xxsim.h

## Purpose
Defines the main SIM and peripheral map for ColdFire 547x/548x systems, including interrupt control, UARTs, slice timers, GPIO, edge-port, and I2C.

## Important APIs/Data Structures
- Publishes CPU/machine/FPU identity, `IOMEMBASE/IOMEMSIZE`, INTC base and offsets, UART bases, timer IRQ assignments, slice-timer bases, GPIO registers, EPORT registers, pin-assignment registers, and I2C base information.
- Provides generic GPIO capability macros and explicit IRQ values for timer, profiler, I2C, and UART sources.

## Control Flow
- Declarative only; initialization code consumes these constants to set up the SoC.

## Dependencies
- Includes `asm/m54xxacr.h`.

## Integration Points
- Central to M54xx platform support for interrupts, PSC/UART serial drivers, timers, GPIO frameworks, and I2C.
- `IOMEMBASE` also feeds common no-MMU/ColdFire access logic for internal-peripheral detection.

## Risks
- The file uses M54xx naming while also coexisting with the more specific PCI and GPT headers, so consumers must select complementary headers carefully.
- Pin-mux register programming is board-critical and not self-validating.

## Test/Build Signals
- Build signal is successful M54xx platform compilation.
- Runtime validation should include timer tick, UART operation, GPIO/EPORT interrupts, and I2C pin-mux correctness.
