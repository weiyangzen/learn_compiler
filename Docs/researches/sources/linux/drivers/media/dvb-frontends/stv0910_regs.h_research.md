# Research: sources/linux/drivers/media/dvb-frontends/stv0910_regs.h

## Purpose

This header is the STV0910 register and bit-field map used by `stv0910.c`. It provides symbolic names for global registers, per-demodulator P1/P2 registers, test registers, DiSEqC registers, transport-stream controls, demod/FEC status, statistics counters, and encoded field descriptors.

## Important APIs/data structures

- `RSTV0910_*` macros define 16-bit register addresses, such as `RSTV0910_MID`, `RSTV0910_I2CCFG`, `RSTV0910_P1_I2CRPT`, `RSTV0910_P2_DMDSTATE`, and `RSTV0910_TSTTSRS`.
- `FSTV0910_*` macros encode fields as packed constants consumed by `write_field()` in `stv0910.c`. The implementation extracts the register address from the high bits, shift from bits 12-15, and mask from the low byte.
- P1 and P2 definitions mirror most demodulator blocks for the two frontends on the same chip.
- `STV0910_NBREGS` and `STV0910_NBFIELDS` document the register-map size represented by the header.

## Control Flow

- The header has no executable control flow. It participates at compile time by expanding register names and field descriptors into constants.
- `stv0910.c` uses direct register macros with `read_reg()` and `write_reg()`, and field macros with `SET_FIELD()`/`write_field()`.
- Shared registers such as `RSTV0910_TSTTSRS` are updated through masked writes in the C file to avoid disturbing the other demodulator path.

## Dependencies

- This header is included by `stv0910.c` and depends only on the C preprocessor.
- Its field encoding is coupled to the `write_field()` implementation in `stv0910.c`; a format change would require code changes there.
- The naming convention is part of the dependency: helper macros in `stv0910.c` concatenate `FSTV0910_P1_`, `FSTV0910_P2_`, `RSTV0910_P1_`, and `RSTV0910_P2_` with symbolic suffixes.

## Integration Points

- Register constants cover chip identity, I2C repeater setup, GPIO, interrupt masks/status, PLL/synthesizer, DiSEqC, TS output, demodulator acquisition, carrier/timing loops, DVB-S Viterbi, DVB-S2 packet delineation, LDPC/BCH status, BER counters, and test controls.
- The per-port P1/P2 split lets `stv0910.c` run the same acquisition and status logic on either demod by selecting a macro prefix or offset.
- Tuner integration indirectly relies on `P1_I2CRPT` and `P2_I2CRPT` definitions for opening and closing the downstream I2C gate.

## Risks

- The packed `FSTV0910_*` format is opaque; incorrect address, shift, or mask bits silently write the wrong hardware field.
- P1/P2 mirrored register names must stay consistent. A missing or mismatched field macro can break the macro concatenation used by `SET_FIELD()` and `GET_REG()`.
- Because these are raw hardware constants, there is no runtime validation that a register belongs to the expected bank or is safe to modify during acquisition.
- Large generated-style headers are prone to drift from datasheet errata; any manual edit should be checked against the hardware documentation and the C driver usage.

## Test/build signals

- Build signal: `stv0910.c` should compile with all referenced `RSTV0910_*` and `FSTV0910_*` names defined.
- Static signal: register names referenced by helper macros should exist for both P1 and P2 where the code selects by demod number.
- Runtime signal: successful probe, I2C repeater control, acquisition, status reads, and DiSEqC operations all depend on this map matching the silicon.
