# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt.h

## Purpose
Declares DVB-T-specific control APIs and tune parameters for CXD2880.

## Important APIs/Data Structures
`struct cxd2880_dvbt_tune_param` contains center frequency in kHz, bandwidth, and HP/LP profile. APIs cover two-phase tuning, sleep register setup, demod lock check, and TS lock check.

## Control Flow
Consumers prepare tune parameters, call `cxd2880_tnrdmd_dvbt_tune1()` for pre-start register setup, then `cxd2880_tnrdmd_dvbt_tune2()` to start output and commit active state. Lock helpers are called after tuning while the demodulator is active.

## Dependencies
Includes common helpers and the generic tuner-demod header, which supplies bandwidth, state, and lock-result types.

## Integration Points
This header is used by the DVB frontend tune path and by generic tuner-demod sleep handling when the active system is DVB-T.

## Risks
Callers must not use these functions on sub-only diversity objects. Tune parameters must reflect supported channel bandwidths and intended profile.

## Test/Build Signals
Compile validates function prototypes and parameter typing. Runtime signals include successful two-phase tune and stable demod/TS lock reporting.
