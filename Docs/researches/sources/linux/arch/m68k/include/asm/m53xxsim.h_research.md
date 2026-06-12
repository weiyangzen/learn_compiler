# Research: sources/linux/arch/m68k/include/asm/m53xxsim.h

## Purpose
Acts as a large register-definition umbrella for M53xx-family ColdFire systems, covering interrupt routing, watchdog, timers, comms, chip configuration, FlexBus, and other on-chip blocks.

## Important APIs/Data Structures
- Exposes family-wide IRQ numbering (`MCFINT_*`, `MCF_IRQ_*`), watchdog registers, interrupt controller addresses, UART/FEC/QSPI/timer bases, power-management and chip-configuration registers, and extensive peripheral bitfield macros.
- Includes assembler-only platform setup support for M5329EVB, alongside many block-specific register groups such as CCM and FBCS.

## Control Flow
- Mostly declarative register metadata.
- In assembler builds, the `m5329EVB_setup` macro performs early SRAM/RAMBAR/bootstrap initialization before normal platform code runs.

## Dependencies
- Includes `asm/m53xxacr.h`.

## Integration Points
- Central definition source for M53xx board support, boot assembly, interrupt code, timers, serial, Ethernet, USB/power, and FlexBus configuration paths.
- Because it is broad, many subsystems include it transitively rather than duplicating per-block constants.

## Risks
- The file is large and multi-domain, so local edits can affect unrelated subsystems.
- Blending board-specific assembler setup with common SoC register definitions increases the chance of accidental coupling and stale assumptions.

## Test/Build Signals
- Build signal is wide compilation coverage across M53xx platform and driver code.
- Runtime validation should include early boot on M5329EVB, interrupt controller operation, UART/FEC access, and any subsystem touched by CCM/FBCS setup.
