# Research: sources/linux/drivers/media/test-drivers/vidtv/Kconfig

## Purpose
This Kconfig fragment declares the virtual DVB test driver used as a reference driver and userspace media-application test source.

## Important APIs/Data Structures
The sole symbol is `DVB_VIDTV`, a tristate option named "Virtual DVB Driver (vidtv)". It selects `CRC32`, which is needed by the DVB table-generation code elsewhere in the vidtv module set.

## Control Flow
When the parent DVB test-driver menu sources this file, users can enable `DVB_VIDTV` if `DVB_CORE`, `MEDIA_SUPPORT`, and `I2C` are available through the parent and local dependencies.

## Dependencies
The fragment depends on `DVB_CORE`, `MEDIA_SUPPORT`, and `I2C`; its build also relies on related vidtv source files for tuner, demodulator, PSI, TS, PES, mux, channel, and S302M encoder components.

## Integration Points
`DVB_VIDTV` controls object inclusion in `vidtv/Makefile`, producing the virtual tuner, demodulator, and bridge modules. The bridge module in turn probes the tuner and demod modules via DVB module helpers.

## Risks
Incorrect dependencies can expose vidtv without the DVB or I2C infrastructure it needs. Since the bridge attempts to load companion modules, a partial build or install can leave the selected feature unusable at runtime.

## Test/Build Signals
Build signals are successful construction of `dvb-vidtv-tuner`, `dvb-vidtv-demod`, and `dvb-vidtv-bridge` when `CONFIG_DVB_VIDTV` is enabled. Runtime signals include module load, DVB adapter/frontend registration, and userspace ability to tune and receive generated TS packets.
