# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_dvbt2.h

## Purpose
Defines DVB-T2 protocol enums and decoded information structures used by CXD2880 tuning and monitor code.

## Important APIs/Data Structures
The header models DVB-T2 profiles, versions, S1/S2 signaling, guard intervals, FFT modes, bandwidths, PAPR, L1-post parameters, PLP code rates/constellations/types/payloads/FEC/modes, and stream types. Key structs are `cxd2880_dvbt2_l1pre`, `cxd2880_dvbt2_plp`, `cxd2880_dvbt2_l1post`, `cxd2880_dvbt2_ofdm`, and `cxd2880_dvbt2_bbheader`.

## Control Flow
There is no executable flow. Monitor routines decode hardware L1-pre, L1-post, PLP, OFDM, and baseband header registers into these structs. Tune code uses the profile enum when selecting base, lite, or auto profile.

## Dependencies
Includes `cxd2880_common.h` for kernel integer types.

## Integration Points
This is the shared data contract between DVB-T2 register monitors, lock/tune helpers, and frontend parameter reporting layers.

## Risks
Many enums include reserved and unknown values. Calculations such as SSI table lookup and profile-specific FEF control must validate values before use. Struct layout changes would affect all monitor consumers.

## Test/Build Signals
Compile signals are successful inclusion by DVB-T2 control and monitor files. Runtime validation should cover L1-pre/post decoding, PLP selection, OFDM reporting, QAM/code-rate extraction, and profile detection.
