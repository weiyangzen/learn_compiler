# Research: sources/linux/drivers/media/dvb-frontends/dvb_dummy_fe.h

## Purpose
`dvb_dummy_fe.h` declares the public attach functions for the dummy DVB frontend driver.

## Important APIs/Data Structures
The header exposes `dvb_dummy_fe_ofdm_attach()`, `dvb_dummy_fe_qpsk_attach()`, and `dvb_dummy_fe_qam_attach()`. There are no public configuration structures because the dummy frontends are fixed by delivery-system type.

## Control Flow
When `CONFIG_DVB_DUMMY_FE` is reachable, the header provides external declarations. Otherwise, each inline stub emits a warning and returns `NULL`.

## Dependencies
It includes Linux DVB frontend definitions and the media frontend API. Callers need no hardware-specific configuration.

## Integration Points
Board drivers can use this header to create placeholder OFDM, QPSK, or QAM frontends and then layer tuner/SEC helpers on top.

## Risks
The disabled stubs make failure visible only at runtime. Callers that do not check for `NULL` after attach can fail later during frontend registration.

## Test/Build Signals
Build coverage should include both enabled and disabled Kconfig paths. Enabled builds should resolve the three exported attach symbols from `dvb_dummy_fe.c`; disabled builds should compile users through the inline fallbacks.
