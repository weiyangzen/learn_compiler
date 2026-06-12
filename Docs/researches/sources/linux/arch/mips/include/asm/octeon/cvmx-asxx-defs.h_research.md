# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-asxx-defs.h

## Purpose
This header describes the ASX interface block CSRs that sit around GMII/MII/RGMII-style Ethernet signaling on Octeon parts. It provides the register map for clock/data tuning, port enablement, wake-on-LAN, loopback, interrupt state, and RLD electrical-drive settings.

## Important APIs/Data Structures
- Address macros such as `CVMX_ASXX_RX_PRT_EN(block_id)`, `CVMX_ASXX_TX_PRT_EN(block_id)`, `CVMX_ASXX_INT_*`, `CVMX_ASXX_RX_WOL*`, and the `RLD_*` tuning registers.
- `void __cvmx_interrupt_asxx_enable(int block);` is the only declared function interface in the file.
- `union cvmx_asxx_*` types model each CSR, including interrupt bits, clock settings, WOL masks/signals, loopback enables, and drive-strength fields.

## Control Flow
The file itself has no substantive runtime logic. Control flow is external: board or MAC setup code programs RX/TX port enable bits, tunes clock/data timing, optionally enables WOL, then enables ASX interrupts.

## Dependencies
- Uses `CVMX_ADD_IO_SEG(...)` for physical CSR addresses.
- Bitfield interpretation depends on `__BIG_ENDIAN_BITFIELD`.
- Register selection is parameterized by `block_id` and, for some CSRs, per-port `offset`.

## Integration Points
- Ethernet interface bring-up code uses RX/TX port enable and clock tuning registers.
- Low-power or wake-up paths integrate through `RX_WOL`, `RX_WOL_MSK`, `RX_WOL_SIG`, and `RX_WOL_POWOK`.
- Signal-integrity or board-tuning code touches the `RLD_*` analog configuration registers.
- Interrupt setup paths call `__cvmx_interrupt_asxx_enable` and then use `INT_REG`/`INT_EN`.

## Risks
- Analog tuning registers are highly board-specific; incorrect values can produce unstable links without obvious software failures.
- Masked `block_id` and `offset` arithmetic can hide invalid caller input.
- The header exposes raw hardware layout only; there is no safety layer for unsupported models or illegal sequencing.

## Test/Build Signals
- Build validation is mainly successful compilation of ASX users.
- Runtime signals include stable link negotiation, correct loopback/WOL behavior, and expected ASX interrupt status transitions.
