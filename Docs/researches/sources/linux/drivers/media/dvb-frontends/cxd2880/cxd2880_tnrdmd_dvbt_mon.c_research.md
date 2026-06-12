# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt_mon.c

## Purpose
Implements DVB-T monitor functions for synchronization, mode/guard, carrier offset, TPS information, packet errors, spectrum sense, SNR, sampling offset, and SSI.

## Important APIs/Data Structures
Public APIs match `cxd2880_tnrdmd_dvbt_mon.h`. The file uses `struct cxd2880_dvbt_tpsinfo`, DVB-T modulation enums, a constellation/code-rate reference dBm table for SSI, and `intlog10()` for SNR.

## Control Flow
Functions validate active DVB-T state, often freeze demod registers, require TPS lock (`sync == 6`), read banked demod registers, decode bitfields, and unfreeze. Diversity wrappers read `diver_sub`; SNR combines main/sub register values. SSI reads RF level, decodes TPS, selects a reference level, and maps relative level into 0-100.

## Dependencies
Depends on common RF monitor helpers, DVB-T control/header definitions, signed conversion, register freeze helpers, and `<linux/int_log.h>`.

## Integration Points
The DVB frontend statistics path uses these monitors to report lock state, BER/PER-related counters, signal strength, SNR, and transmission parameters.

## Risks
Functions can return `-EAGAIN` when TPS/sync data is not stable. Reserved TPS values can invalidate SSI calculations. Register freeze/unfreeze must remain balanced to avoid stale monitor reads.

## Test/Build Signals
Build validates all monitor declarations. Runtime tests should verify lock progression, TPS decode, carrier offset scaling by bandwidth, SNR/SSI values, packet-error readiness, and diversity branch behavior.
