# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_dtv.h

## Purpose
Defines generic digital-TV system and bandwidth enums shared by CXD2880 DVB-T and DVB-T2 control paths.

## Important APIs/Data Structures
`enum cxd2880_dtv_sys` distinguishes unknown, DVB-T, DVB-T2, and any. `enum cxd2880_dtv_bandwidth` maps known bandwidths to MHz-like values, including 1.7, 5, 6, 7, and 8 MHz.

## Control Flow
This header has no runtime flow. Tuning code passes these enum values into common tune helpers, while monitor code checks `tnr_dmd->sys` and `tnr_dmd->bandwidth` before reading or scaling registers.

## Dependencies
It is self-contained and used by `cxd2880_tnrdmd.h`, DVB-T/T2 tune parameters, and monitor implementations.

## Integration Points
The enums provide common vocabulary between frontend properties, tuner-demod state, and modulation-specific algorithms.

## Risks
Bandwidth enum numeric values are used in arithmetic scaling for carrier offset and related calculations. Treating `UNKNOWN` or unsupported bandwidths as valid can produce `-EINVAL` or bad measurements.

## Test/Build Signals
Compile coverage comes from all tuning and monitor users. Runtime signals include successful tuning and correctly scaled carrier offset for supported bandwidths.
