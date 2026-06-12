# Research: sources/linux/drivers/media/dvb-frontends/stv0367_regs.h

## Purpose

`stv0367_regs.h` is a generated-style register map for the STV0367 terrestrial/cable demodulator. It does not implement behavior; it names hardware register addresses and bit-field labels so driver code can perform typed-looking register reads, writes, and masked updates through shared helper routines. The file covers both the terrestrial/COFDM side (`R367TER_*`, `F367TER_*`) and the cable/QAM side (`R367CAB_*`, `F367CAB_*`), including shared top-level controls at `0xf000` through mode-specific demodulator, FEC, transport-stream, and test/status blocks.

## Important APIs/Data Structures

There are no C functions or structs in this file. Its API is the set of preprocessor constants:

- `R367TER_*` and `R367CAB_*` constants encode 16-bit register addresses such as `R367TER_ID`, `R367TER_TOPCTRL`, `R367CAB_CTRL_1`, and `R367CAB_FEC_STATUS`.
- `F367TER_*` and `F367CAB_*` constants encode field labels as `0xAAAAMM`-style values, where the high bits carry the register address and the low byte carries the mask. This mirrors the bit-label convention used by DVB frontend helpers that derive register address, mask, and shift position from one integer label.
- Shared top controls include I2C repeater/gate fields, standby/core/FEC state, transport-stream disable, clock selection, GPIO, DAC, PLL, ADC, and test bus controls.
- Terrestrial blocks include AGC, carrier/timing loops, symbol recovery, TPS, Viterbi/FEC, Reed-Solomon, transport stream, BER/error counters, SFEC, and debug observability fields.
- Cable blocks include QAM control/status, AGC, IQ demodulation, timing recovery, equalizer, finite-state machine thresholds/status, FEC, BERT, output format, and TSMF transport-stream filtering/status registers.

## Control Flow

The header has no runtime control flow. At compile time it contributes constants to source files that include it. Runtime control flow appears in the consuming driver: a register helper can take a register constant for whole-register access or a field constant for masked read/modify/write. Driver logic will select either the terrestrial or cable namespace depending on configured delivery mode, then use these labels to program acquisition, tracking, lock detection, and transport output.

## Dependencies

The file has only a GPL header guard and preprocessor definitions; it does not include other headers. Its practical dependency is the register-access convention used by ST DVB frontend drivers: field labels must be decoded consistently by helpers that know how to split address and mask. It is also tightly coupled to the STV0367 hardware register layout and to any source files that expect these exact names.

## Integration Points

`stv0367_regs.h` integrates with the STV0367 frontend implementation by providing the symbolic vocabulary for low-level hardware access. Mode selection is visible in shared fields such as `F367TER_QAM_COFDM`/`F367CAB_QAM_COFDM`, while later register ranges separate COFDM and QAM acquisition paths. The register labels are also integration contracts for debug/status reporting, BER/SNR calculations, TS output setup, I2C repeater control, and tuner interaction through the demodulator.

## Risks

The largest risk is silent hardware misprogramming: an incorrect address or mask can compile cleanly and fail only on real hardware. The field-label encoding assumes masks are contiguous enough for generic mask-position extraction; nonstandard fields would break generic helpers. The file also duplicates shared top-level addresses in both TER and CAB namespaces, so consumers must be consistent about which prefix they use. Because the definitions are flat macros, there is no type checking to prevent passing a field label where a register address is expected.

## Test/Build Signals

Build coverage comes from compiling STV0367 frontend sources that include this header and reference these macros. Useful runtime signals are successful chip identification through `R367*_ID`, I2C repeater operation through `R367*_I2CRPT`, lock/status transitions through `R367TER_STATUS` or `R367CAB_CTRL_STATUS`/`FEC_STATUS`, sane BER/error counters, and valid transport-stream output. Hardware regression tests should exercise both DVB-T/COFDM and DVB-C/QAM paths because the header contains independent register blocks for both.
