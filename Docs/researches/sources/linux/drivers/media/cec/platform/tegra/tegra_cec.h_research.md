# Research: sources/linux/drivers/media/cec/platform/tegra/tegra_cec.h

## Purpose
This header defines the Tegra CEC hardware register map and bitfield constants used by `tegra_cec.c`.

## Important APIs/Data Structures
It defines offsets for software/hardware control, input filter, TX/RX registers, timing registers, interrupt status/mask, and debug registers. Bit constants describe logical address masks, snoop mode, NAK modes, TX/RX flags, timing field shifts, interrupt bits, and debug fields.

## Control Flow
The header has no executable flow. It provides symbolic values used by Tegra adapter enable, transmit formatting, interrupt handling, and monitor-all mode configuration.

## Dependencies
It depends on Linux bit macros via the including C file. The values are specific to the Tegra CEC controller register layout.

## Integration Points
`tegra_cec.c` includes this header and uses it for every MMIO operation. The Makefile builds the C file as `tegra_cec.o`.

## Risks
Incorrect field shifts or interrupt masks would misprogram timing, logical address reception, or TX/RX completion handling. Because these are constants, most errors are runtime-only.

## Test/Build Signals
Compilation checks symbol availability. Runtime validation is visible in correctly timed CEC transfers, expected interrupt status handling, and successful monitor-all snoop bit toggling.
