# Research: sources/linux/drivers/media/dvb-frontends/tdhd1.h

## Purpose
`tdhd1.h` provides ALPS TDHD1-204A tuner-module support for a TDA10046-based DVB-T frontend. It packages a `tda1004x_config` and defines a tuner parameter-setting helper for the module's PLL.

## Important APIs and Data Structures
`alps_tdhd1_204a_config` is a static `struct tda1004x_config` with demod address `0x8`, inverted spectrum, 4 MHz crystal, default AGC, 36.17 MHz IF, and a firmware request callback. `alps_tdhd1_204a_tuner_set_params()` computes a PLL divisor from DVB-T frequency and writes four bytes to tuner I2C address `0x61`.

## Control Flow
The tuner helper reads `dtv_property_cache.frequency`, computes `(frequency + 36166666) / 166666`, selects band-control byte values for VHF, UHF, or high-UHF ranges, opens the demodulator I2C gate if available, and sends one I2C write. Invalid frequency ranges return `-EINVAL`.

## Dependencies
The header includes `tda1004x.h` and assumes I2C/DVB types are available. It declares but does not define `alps_tdhd1_204_request_firmware()`, so including board code must provide that function.

## Integration Points
This file is intended for board drivers that instantiate the ALPS module. The static config feeds `tda10046_attach()`, and the tuner helper can be assigned to frontend tuner ops with `fe->tuner_priv` holding the I2C adapter.

## Risks
As a header with static objects/functions, every includer gets its own copies. The firmware callback is only forward-declared. The I2C gate is opened but not explicitly closed on the successful path in this helper, so caller/demodulator behavior must be checked in context. Supported frequency ranges are hardcoded.

## Test and Build Signals
Build validation requires the including board file to define the firmware request function. Runtime signals include successful TDA10046 attach with this config, valid tuner writes at VHF and UHF frequencies, and DVB-T lock after tuning through the module.
