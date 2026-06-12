# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2.h

## Purpose
Declares DVB-T2-specific control APIs and tune parameters for CXD2880.

## Important APIs/Data Structures
`enum cxd2880_tnrdmd_dvbt2_tune_info` reports tune status such as invalid PLP ID. `struct cxd2880_dvbt2_tune_param` carries frequency, bandwidth, data PLP ID, profile, and tune info. `CXD2880_DVBT2_TUNE_PARAM_PLPID_AUTO` requests automatic PLP selection.

## Control Flow
Callers execute two-phase tuning, optionally configure PLP, then poll demod or TS lock. Additional helpers handle sleep register setup, diversity FEF configuration, and L1-post validity checks.

## Dependencies
Includes common helpers and the generic tuner-demod header for shared state, lock, bandwidth, and DVB-T2 profile definitions.

## Integration Points
The frontend tune path uses this interface to translate DVB-T2 frontend properties into register-level operation. The generic sleep function calls the DVB-T2 sleep setting when needed.

## Risks
Automatic PLP selection may not pick the intended service. Fixed PLP IDs require valid L1 signaling. Some helpers are valid only on main/single objects, not sub-only diversity objects.

## Test/Build Signals
Compile validates all control prototypes. Runtime signals include lock with auto PLP, lock with selected PLP, and correct `-EAGAIN`/invalid-PLP behavior while L1 data is incomplete.
