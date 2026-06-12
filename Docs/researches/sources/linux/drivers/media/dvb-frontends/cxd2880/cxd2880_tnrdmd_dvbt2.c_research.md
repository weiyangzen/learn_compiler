# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2.c

## Purpose
Implements DVB-T2-specific tuning, profile/PLP setup, sleep setup, diversity FEF handling, L1-post validation, and lock checks for CXD2880.

## Important APIs/Data Structures
Public APIs include `cxd2880_tnrdmd_dvbt2_tune1()`, `tune2()`, `sleep_setting()`, demod/TS lock checks, `set_plp_cfg()`, `diver_fef_setting()`, and `check_l1post_valid()`. It consumes `struct cxd2880_dvbt2_tune_param` and DVB-T2 profile/PLP types.

## Control Flow
`tune1()` validates role/state, rejects `PROFILE_ANY` in diversity mode, runs common tune phase 1 for DVB-T2, applies bandwidth/clock register setup to main/sub, sets profile, and programs auto or fixed data PLP. `tune2()` chooses FEF intermittent control by profile and saved config, runs common phase 2, and records active state. Lock checks mirror DVB-T logic using DVB-T2 monitor sync status. PLP and L1 helpers write/read banked demod registers.

## Dependencies
Depends on `cxd2880_tnrdmd.h`, DVB-T2 monitor functions, common register helpers, and DVB-T2 data definitions.

## Integration Points
Used by the frontend tune path for DVB-T2 and by common sleep handling when the current system is DVB-T2. Monitor functions provide OFDM/L1 data for FEF and validation decisions.

## Risks
Wrong PLP selection can tune the RF channel but fail service extraction. Diversity profile restrictions and FEF control must match signal profile. L1-post-dependent helpers can return `-EAGAIN` until signaling is valid.

## Test/Build Signals
Build checks symbol links to monitor and common tune layers. Runtime tests should cover base/lite/auto profile, fixed and automatic PLP, L1-post readiness, single vs diversity lock, and FEF mixed-signal handling.
