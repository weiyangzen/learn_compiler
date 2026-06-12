# Research: sources/linux/drivers/media/dvb-frontends/mt352_priv.h

## Purpose
This private header defines MT352 register addresses, byte helper macros, chip id, and a default IF scaling constant for the Zarlink DVB-T driver.

## Important APIs/data structures
- `ID_MT352` is the expected chip id value `0x13`.
- `msb(x)` and `lsb(x)` extract register bytes for 16-bit values.
- `enum mt352_reg_addr` names status, interrupt, SNR, Viterbi/RS counters, AGC, frequency/timing offsets, TPS registers, reset/control registers, tuner control, clock/config, and ADC registers.
- `IF_FREQUENCYx6` encodes the assumed IF frequency in one-sixth-MHz units for channel-frequency readback.

## Control flow
There is no executable control flow. `mt352.c` uses these constants to verify the chip id, program TPS/acquisition registers, calculate readback properties, and read status/statistics.

## Dependencies
The header has no includes and is private to the MT352 implementation.

## Integration points
The enum values are the register contract between `mt352.c` and the demodulator. `msb`/`lsb` are used when constructing multi-byte register writes. `IF_FREQUENCYx6` is used by `mt352_get_parameters()` to estimate tuned frequency from hardware divider values.

## Risks
Wrong register values can break all hardware access. `IF_FREQUENCYx6` is a simplifying assumption tied to a 36.166 MHz IF; boards with different IF settings may get inaccurate frequency readback. The byte helpers do not mask signedness beyond simple shifts, so callers should pass already bounded integer values.

## Test/build signals
Build signals are successful compilation of `mt352.c`. Runtime validation includes chip id `0x13`, correct TPS programming/readback, stable lock status, and sensible BER/AGC/SNR/uncorrected block register reads.
