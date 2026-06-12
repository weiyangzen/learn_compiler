# Research: sources/linux/drivers/media/dvb-frontends/zl10353_priv.h

## Purpose
Provides private chip IDs, byte helpers, and register address names for the ZL10353 demodulator implementation.

## Important APIs/Data Structures
- Chip IDs: `ID_ZL10353`, `ID_CE6230`, and `ID_CE6231`.
- Byte macros: `msb(x)` and `lsb(x)` for 16-bit register values.
- `enum zl10353_reg_addr` names interrupt, status, AGC, SNR, Reed-Solomon, TPS, clock, reset, acquisition, tuner, and chip-ID registers.

## Control Flow
This header has no runtime logic. `zl10353.c` uses the symbolic register names to read status/TPS data and write demodulator setup sequences.

## Dependencies
No external includes are required by this file. It is private to the demodulator driver and not intended as a board-facing API.

## Integration Points
The register names create the contract between high-level frontend operations in `zl10353.c` and the hardware register map. The chip ID constants define which silicon variants `zl10353_attach()` accepts.

## Risks
Incorrect register definitions would silently corrupt tuning and status behavior. The helpers assume 16-bit values; using them for wider values would truncate.

## Test/Build Signals
Compile coverage comes through `zl10353.c`. Runtime signal is successful attach for the listed IDs and correct operation of register-based status, TPS decoding, and tuning setup.
