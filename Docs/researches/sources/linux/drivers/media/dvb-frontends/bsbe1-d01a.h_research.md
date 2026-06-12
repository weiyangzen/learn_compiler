# Research: sources/linux/drivers/media/dvb-frontends/bsbe1-d01a.h

## Purpose
`bsbe1-d01a.h` provides static configuration data for the ALPS BSBE1-D01A satellite frontend variant using an STV0288 demodulator and STB6000 tuner. It is a board-support header, not a standalone driver.

## Important APIs/Data Structures
- `stv0288_bsbe1_d01a_inittab[]` is a register/value initialization script for the STV0288 demodulator, terminated by `0xff, 0xff`.
- `stv0288_bsbe1_d01a_config` is a `struct stv0288_config` with demod address `0x68`, `min_delay_ms = 100`, and the init table pointer.

## Control Flow
There is no runtime control flow in the header. Board code includes the header, passes `stv0288_bsbe1_d01a_config` to the STV0288 attach path, and the STV0288 driver later replays `inittab` during initialization.

## Dependencies
It includes `stb6000.h` and `stv0288.h`, so consumers must compile with those tuner/demod definitions available. The config object is declared `static`, creating one translation-unit-local copy for each includer.

## Integration Points
This header integrates ALPS module-specific demod initialization into board drivers that wire STV0288 with STB6000. It does not itself install tuner ops or call I2C; it supplies data for other frontend/tuner drivers.

## Risks
Because the init table is a raw register script, any byte error can break demod initialization. Static definitions in headers can duplicate data in every translation unit that includes it. There is no compile-time validation that the table is suitable for the exact board wiring or tuner pairing.

## Test/Build Signals
Build signals are successful compilation of board code including this header with STV0288/STB6000 support. Runtime signals are STV0288 attach success, table replay without I2C errors, and lock after a normal DVB-S tune using the paired tuner.
