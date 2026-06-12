# Research: sources/linux/drivers/media/dvb-frontends/lgdt3306a.h

## Purpose
Defines the public board-facing contract for the LGDT3306A demodulator driver, including transport stream mode choices, clock/polarity controls, IF configuration, and the legacy attach API.

## Important APIs and Data Structures
`enum lgdt3306a_mpeg_mode`, `enum lgdt3306a_tp_clock_edge`, and `enum lgdt3306a_tp_valid_polarity` describe TS output wiring. `struct lgdt3306a_config` carries I2C address, QAM/VSB IF frequencies, repeater denial, spectral inversion, MPEG/clock/valid polarity, 24 or 25 MHz crystal selection, and optional returned frontend/I2C adapter pointers. `lgdt3306a_attach()` returns a `struct dvb_frontend *` when the driver is reachable.

## Control Flow
The header has no runtime control flow beyond the Kconfig-gated inline stub. If `CONFIG_DVB_LGDT3306A` is reachable, callers link to the real attach function; otherwise the inline stub logs that the driver is disabled and returns `NULL`.

## Dependencies
Includes `<linux/i2c.h>` and `<media/dvb_frontend.h>` because callers pass I2C adapters and receive DVB frontend objects. It depends on Kconfig symbol reachability to decide whether attach is external or stubbed.

## Integration Points
Used by board and bridge drivers that need to instantiate an LGDT3306A demodulator and optionally receive a muxed tuner adapter through the config pointers.

## Risks
The config owns hardware assumptions that the C driver trusts: wrong IF frequency, crystal value, TS polarity, or repeater settings will compile cleanly but fail at runtime. The returned pointer fields must be valid when I2C-client probing expects to write through them.

## Test and Build Signals
Compile-time signal is successful inclusion with `CONFIG_DVB_LGDT3306A` enabled or disabled. Runtime signal is a non-NULL frontend from `lgdt3306a_attach()` and usable returned tuner adapter when muxing is requested.
