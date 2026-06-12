# Research: sources/linux/arch/m68k/include/asm/m5441xsim.h

## Purpose
Provides the ColdFire 5441x register and IRQ map, spanning three interrupt controllers and a broad set of communications, GPIO, power, and RTC peripherals.

## Important APIs/Data Structures
- Defines CPU identity, machine/FPU markers, `IOMEMBASE/IOMEMSIZE`, reset registers, three INTC controller address groups, and many source-number macros (`MCFINT0_*`, `MCFINT1_*`, `MCFINT2_*`).
- Publishes peripheral bases and IRQ mappings for PIT, UART0-9, dual FEC, six I2C blocks, EPORT, RTC, and large GPIO banks with pin-assignment registers.

## Control Flow
- Declarative only, but organizes the interrupt model into controller-local source numbers that are then lifted into Linux IRQ values via vector-base math.

## Dependencies
- Includes `asm/m54xxacr.h`.

## Integration Points
- Serves as the primary SoC-definition header for M5441x board support, serial stacks, networking, RTC, GPIO, and interrupt setup.
- The `IOMEMBASE` definition also feeds no-MMU/ColdFire I/O logic that distinguishes internal peripherals.

## Risks
- Three interrupt controllers and ten UART instances create a large routing surface where off-by-one vector mistakes are easy.
- The header contains many absolute addresses; board or MMU assumptions must stay aligned with those fixed mappings.

## Test/Build Signals
- Build signal is successful M5441x platform support with multi-UART and multi-I2C drivers.
- Runtime validation should include controller-specific IRQ routing, serial access across controller groups, RTC interrupts, and GPIO mux correctness.
