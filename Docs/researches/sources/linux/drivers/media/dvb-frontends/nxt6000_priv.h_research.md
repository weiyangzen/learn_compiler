# Research: sources/linux/drivers/media/dvb-frontends/nxt6000_priv.h

## Purpose
This private header defines the NXT6000 register map and bit masks used by `nxt6000.c`. It translates demodulator concepts such as RS/Viterbi/OFDM lock, guard interval, inversion, AGC, BER, tuner I2C gate, diagnostics, and transport format into register addresses and fields.

## Important APIs/Data Structures
The file is a macro table. Important groups include RS correction/status registers, BER control and timer registers, Viterbi status/interrupt/BER registers, OFDM core control/status/mode/guard/AGC/inversion registers, symbol recovery and TPS received fields, SNR/AGC registers, tuner I2C gate (`ENABLE_TUNER_IIC`), diagnostic and TS format registers, and the expected ASIC revision `NXT6000ASICDEVICE`.

## Control Flow
There is no executable control flow. The constants drive conditional logic in `nxt6000_read_status()`, setup writes, bandwidth/guard/mode setters, and attach-time chip detection.

## Dependencies
It is private to the NXT6000 implementation and assumes Linux integer macro usage only. It is included before `nxt6000.h` in `nxt6000.c`.

## Integration Points
`nxt6000.c` uses these constants to program defaults, open/close the tuner I2C gate, read lock state, compute signal metrics, and verify hardware identity. Board drivers should use `nxt6000.h`, not this file.

## Risks
The file contains duplicate alias definitions and legacy comments, which makes mechanical cleanup risky. Since register reads in the C file often do not propagate errors, wrong constants can appear as simple no-lock behavior. Several bit masks are narrow and must match exact silicon documentation.

## Test/Build Signals
Build validation is successful inclusion by `nxt6000.c`. Runtime validation includes expected `OFDM_MSC_REV`, correct lock bit interpretation, stable BER/SNR readings, and working tuner I2C gate control.
