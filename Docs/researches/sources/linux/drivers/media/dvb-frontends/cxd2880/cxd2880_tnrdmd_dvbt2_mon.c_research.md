# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2_mon.c

## Purpose
Implements DVB-T2 monitor/readback functions for synchronization, carrier offset, L1 signaling, PLP information, baseband headers, TS rate, spectrum sense, SNR, packet errors, sampling offset, modulation/code rate, profile, and SSI.

## Important APIs/Data Structures
Functions populate `cxd2880_dvbt2_l1pre`, `cxd2880_dvbt2_l1post`, `cxd2880_dvbt2_plp`, `cxd2880_dvbt2_ofdm`, and `cxd2880_dvbt2_bbheader`. It uses reference dBm tables for SSI and `intlog10()` for SNR.

## Control Flow
Most functions validate active state and `CXD2880_DTV_SYS_DVBT2`, freeze demod registers for coherent snapshots, check sync or L1-post-valid bits, select the proper bank, read raw bytes, decode bitfields into enums/structs, then unfreeze. Diversity wrappers redirect to `diver_sub` where applicable. SNR and SSI combine main/sub values in diversity mode.

## Dependencies
Depends on common monitor RF-level helpers, DVB-T2 control/header definitions, register I/O, signed conversion, and `<linux/int_log.h>`.

## Integration Points
The frontend statistics and get-frontend paths consume these monitors. DVB-T2 tune code uses OFDM and L1-post validation helpers for FEF and PLP behavior.

## Risks
Many monitors return `-EAGAIN` before sync or L1-post data is ready. Reserved enum values must not index tables unchecked. Freeze/unfreeze balance is critical on error paths.

## Test/Build Signals
Build validates all declared monitor APIs. Runtime tests should inspect sync progression, L1-pre/post decode, PLP enumeration, SNR/SSI, packet errors, and sampling offset on real DVB-T2 signals.
