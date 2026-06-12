# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_dyn_defaults.h

## Purpose
`smu7_dyn_defaults.h` defines default SMU7 dynamic-power-management tuning constants used to seed firmware or driver tables when platform data does not override them.

## Important APIs/data structures
- `SMU7_VOTINGRIGHTSCLIENTS_DFLT0` through `SMU7_VOTINGRIGHTSCLIENTS_DFLT7` define default voting-rights client masks.
- Thermal and idle defaults include `SMU7_THERMALPROTECTCOUNTER_DFLT`, `SMU7_STATICSCREENTHRESHOLD_DFLT`, and `SMU7_GFXIDLECLOCKSTOPTHRESHOLD_DFLT`.
- Clock/voltage control defaults include `SMU7_REFERENCEDIVIDER_DFLT`, `SMU7_ULVVOLTAGECHANGEDELAY_DFLT`, `SMU7_CGULVPARAMETER_DFLT`, and `SMU7_CGULVCONTROL_DFLT`.
- Activity targets include `SMU7_TARGETACTIVITY_DFLT`, `SMU7_MCLK_TARGETACTIVITY_DFLT`, and `SMU7_SCLK_TARGETACTIVITY_DFLT`.

## Control flow
There is no runtime control flow. The header supplies compile-time constants for other SMU7 code to consume.

## Dependencies
This header has no include dependencies beyond its guard. Consumers must know the firmware table fields or register programming contexts associated with each constant.

## Integration points
SMU7 DPM table construction and SMC parameter initialization code can include this header to apply baseline values for voting rights, thermal protection, ULV, and activity thresholds.

## Risks
The values are opaque hardware/firmware tuning constants, so changing them without firmware knowledge can destabilize DPM behavior, thermal response, or clock residency. Because this file only defines constants, unused or stale defaults may not be noticed by compile-time checks.

## Test/build signals
Build tests only confirm macro availability. Runtime validation should compare generated SMU7 SMC tables against expected defaults and observe DPM behavior under idle, graphics, memory, and thermal-load scenarios.
