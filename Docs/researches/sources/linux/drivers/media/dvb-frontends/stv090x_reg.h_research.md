# Research: sources/linux/drivers/media/dvb-frontends/stv090x_reg.h

## Purpose
`stv090x_reg.h` is the register map for the STV0900/STV0903 demodulator family. It defines absolute register addresses, path-parameterized register address macros, and bitfield offset/width constants consumed by `stv090x.c` through helper macros in `stv090x_priv.h`.

This file has no executable code. Its purpose is to make hardware register programming in the implementation readable and mechanically consistent.

## Important APIs/Data Structures
The file's API is a large macro namespace:

- Common chip registers such as `STV090x_MID`, `STV090x_OUTCFG`, `STV090x_MODECFG`, IRQ status/mask registers, clock/GPIO/power/test registers, PLL and standby registers, and global TS registers.
- Parameterized common peripheral registers such as `STV090x_GPIOxCFG(x)`, `STV090x_AGCRFxCFG(x)`, and `STV090x_DISEQCOxCFG(x)`.
- Path-specific register families using `STV090x_Px_<NAME>(x)` plus concrete `STV090x_P1_<NAME>` and `STV090x_P2_<NAME>` aliases. These cover I2C repeater control, DiSEqC TX/RX, demodulator acquisition, carrier/timing loops, Viterbi/FEC, LDPC/MODCOD controls, packet delineation, MIS/ISI filtering, TS FIFO/output, and error counters.
- For each bitfield, offset and width macros named `STV090x_OFFST_<FIELD>`/`STV090x_WIDTH_<FIELD>` for common registers or `STV090x_OFFST_Px_<FIELD>`/`STV090x_WIDTH_Px_<FIELD>` for path-specific registers.

Important register groups include:

- Identification and chip setup: `MID`, `I2CCFG`, `SYNTCTRL`, `NCOARSE`, `GENCFG`, `TSTRES*`, and `STOPCLK*`.
- I2C repeater/gate: `P1_I2CRPT`, `P2_I2CRPT`, and fields such as `I2CT_ON_FIELD` and `ENARPT_LEVEL_FIELD`.
- Acquisition/demodulation: `DEMOD`, `DMDMODCOD`, `DSTATUS`, `DSTATUS2`, `DMDCFGMD`, `DMDCFG2`, `DMDISTATE`, `DMDSTATE`, `CORRELMANT`, `CORRELABS`, timing registers, carrier-frequency registers, and symbol-rate registers.
- DVB-S/Viterbi and DVB-S2/LDPC controls: Viterbi threshold/current-puncture registers, MODCOD list registers, LDPC error counters, packet delineator controls/status, and PLS/MIS registers.
- Transport stream: `TSCFGH`, `TSCFGM`, `TSCFGL`, `TSSPEED`, `TSSTATUS`, bitrate, insertion/deletion, and stream mux fields.
- DiSEqC: `DISTXCTL`, `DISRXCTL`, `DISRX_ST*`, `DISTXDATA`, `DISTXSTATUS`, and 22 kHz registers.
- Metrics/error counters: AGC/power/noise registers, PER/BER error counters, FEC spy registers, and packet counters.

## Control Flow
The implementation does not iterate over this header directly. Instead, control flow in `stv090x.c` selects registers by logical operation and demodulator path.

For path-specific operations, `STV090x_READ_DEMOD(state, NAME)` expands to either `STV090x_P1_NAME` or `STV090x_P2_NAME`, depending on `state->demod`. Bitfield helpers then use this header's offset/width constants to edit fields before writing the byte back.

Hardware setup code writes global and path-specific register sequences from static init arrays in `stv090x.c`; those arrays are built from the address macros here. Search code repeatedly programs acquisition registers such as symbol-rate bounds, carrier-frequency bounds, demodulator state, timing thresholds, and DVB-S/DVB-S2 enables. Status/metric code reads status, noise, AGC, TS FIFO, and error-counter registers defined here.

## Dependencies
This header is intentionally macro-only and depends only on C preprocessor inclusion. It is designed to be included before `stv090x_priv.h` so private helper macros can paste register and field names.

Its naming scheme is a dependency for the rest of the driver. `stv090x_priv.h` assumes exact names like `STV090x_P1_<reg>`, `STV090x_P2_<reg>`, `STV090x_OFFST_Px_<field>`, and `STV090x_WIDTH_Px_<field>`.

The values depend on the STV0900/STV0903 hardware specification. The driver treats them as authoritative hardware constants.

## Integration Points
The direct integration point is `stv090x.c`, via `stv090x_priv.h`'s register and bitfield macros.

The register map also integrates with board-visible behavior indirectly. Public config choices such as demodulator path, TS mode, TS clock, ADC range, I2C repeater level, clock mode, DiSEqC envelope mode, PLS code, and MIS stream id all become writes to registers defined here.

Hardware revision support integrates through fields such as `MID` and through cut-specific register values in `stv090x.c`. New chip cuts may require updates to both init tables and this register map if new fields are used.

## Risks
A wrong address or field offset in this file can silently misprogram hardware. Because most registers are byte-sized and many writes are read-modify-write operations, an incorrect width or offset can affect unrelated fields.

The parameterized path macros encode address spacing and direction. If the path address formula is wrong for any register family, both P1 and P2 concrete macros inherit the error.

There are duplicate field-name patterns in different register groups, and some fields omit the `_FIELD` suffix style used elsewhere. Code changes need to use the exact macro names expected by `STV090x_SETFIELD*` and `STV090x_GETFIELD*`.

The header is large and generated-looking, which makes manual review difficult. Mechanical edits risk introducing subtle naming inconsistencies that only compile coverage or hardware testing will catch.

## Test/Build Signals
The primary build signal is successful compilation of `stv090x.c`, because token-pasted accesses will fail if a register or field macro is missing.

Runtime validation signals include successful chip identification through `MID`, correct I2C repeater operation, stable acquisition for DVB-S/DVB-S2/DSS, valid TS FIFO lock/status, working DiSEqC TX/RX, sane AGC/CNR/error-counter readings, correct MIS/PLS behavior, and correct operation of both STV0900 demodulator paths.

No standalone test harness is present for this register map. Register-map changes should be checked with compile testing and hardware-level regression tests.
