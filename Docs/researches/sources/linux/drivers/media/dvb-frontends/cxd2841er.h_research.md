# Research: sources/linux/drivers/media/dvb-frontends/cxd2841er.h

## Purpose
Public attachment and board-configuration header for the Sony CXD2841ER-family digital demodulator driver. It lets bridge/card drivers describe I2C address, crystal selection, and behavior flags, then attach either the satellite or terrestrial/cable frontend variant when `CONFIG_DVB_CXD2841ER` is reachable.

## Important APIs/Data Structures
`struct cxd2841er_config` carries `i2c_addr`, `xtal`, and bitwise `flags`. `enum cxd2841er_xtal` identifies 20.5 MHz, 24 MHz, and 41 MHz reference crystals. Flag macros cover gate control, automatic IF, serial TS, ASCOT tuner integration, early tuning, lock-wait suppression, AGC polarity, and TS bit behavior. The exported APIs are `cxd2841er_attach_s()` and `cxd2841er_attach_t_c()`.

## Control Flow
Consumers include this header, populate `cxd2841er_config`, and call one of the attach helpers with an `i2c_adapter`. With the driver enabled, the declarations resolve to the real implementation elsewhere. With the driver disabled, inline stubs log a warning and return `NULL`.

## Dependencies
Depends on DVB frontend core types from `<linux/dvb/frontend.h>`, I2C adapter typing from kernel headers included by that stack, and Kconfig symbol `CONFIG_DVB_CXD2841ER`.

## Integration Points
The header is the contract between board/bridge drivers and the CXD2841ER demodulator implementation. Its flags directly influence hardware setup such as TS mode, IF choice, tuner control, and lock polling policy.

## Risks
Incorrect crystal or flag selection can produce silent tuning failures, wrong TS electrical behavior, or bad lock timing. Stub behavior returns `NULL`, so callers must handle disabled-driver builds cleanly.

## Test/Build Signals
Build coverage comes from compiling users under enabled and disabled `CONFIG_DVB_CXD2841ER` settings. Runtime signals are successful frontend attach, correct DVB ops registration, and board-specific tune/lock behavior.
