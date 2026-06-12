# Research: sources/linux/arch/m68k/include/asm/m523xsim.h

## Purpose
Defines the ColdFire 523x SIM/IPSBAR register layout, IRQ mapping, and peripheral bases for memory, communication, GPIO, and timer subsystems.

## Important APIs/Data Structures
- Exposes dual interrupt-controller base addresses, IRQ source numbers, and derived Linux IRQ values for UART, FEC, PIT, QSPI, and I2C.
- Defines SDRAM, reset, UART, FEC, QSPI, GPIO, timer, and I2C register base macros for the M523x family.

## Control Flow
- Declarative only: board setup and drivers use the constants to program hardware and hook interrupts.
- The control model assumes vectors based at `MCFINT_VECBASE` and two interrupt controller blocks.

## Dependencies
- Includes `asm/m52xxacr.h`.

## Integration Points
- Used by common ColdFire interrupt code and by M523x-specific drivers or board files.
- GPIO consumers depend on the various `MCFGPIO_*` address groups and pin-mux registers matching the exact package layout.

## Risks
- Large address tables increase the chance of copy/paste or offset mistakes, especially across related ColdFire families.
- Similar naming across families can encourage accidental cross-family header reuse.

## Test/Build Signals
- Build signal is correct compilation of M523x board support.
- Runtime validation includes boot-time memory controller setup, serial console access, IRQ delivery, and FEC/QSPI operation.
