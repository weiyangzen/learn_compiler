# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt.c

## Purpose
Implements DVB-T-specific tuning, sleep setup, and lock detection for the CXD2880 tuner-demodulator.

## Important APIs/Data Structures
Public functions are `cxd2880_tnrdmd_dvbt_tune1()`, `cxd2880_tnrdmd_dvbt_tune2()`, `cxd2880_tnrdmd_dvbt_sleep_setting()`, `cxd2880_tnrdmd_dvbt_check_demod_lock()`, and `cxd2880_tnrdmd_dvbt_check_ts_lock()`. Static helpers apply DVB-T demod register settings, sleep settings, and HP/LP profile selection.

## Control Flow
`tune1()` validates pointers, state, and diversity role, then runs common tune phase 1 for `CXD2880_DTV_SYS_DVBT`, applies bandwidth/clock-specific DVB-T demod settings to main and optional sub, and writes the profile. `tune2()` runs common tune phase 2, marks main/sub active, and records frequency, system, and bandwidth. Lock checks read DVB-T sync status; diversity mode treats either branch lock as success and only reports unlocked when both branches detect unlock.

## Dependencies
Depends on `cxd2880_tnrdmd.h`, DVB-T monitor sync functions, common register I/O, and DVB-T metadata definitions.

## Integration Points
Called by higher frontend tune operations after frontend properties are converted into `struct cxd2880_dvbt_tune_param`.

## Risks
State and diversity checks are strict. Wrong bandwidth/clock combinations or profile selection can prevent lock. Lock detection depends on monitor status `sync_stat == 6` and TS lock bits.

## Test/Build Signals
Build validates monitor and common tune symbol links. Runtime tests should cover 5/6/7/8 MHz DVB-T tunes, HP/LP profile behavior, sleep after active, and demod/TS lock polling in single and diversity modes.
