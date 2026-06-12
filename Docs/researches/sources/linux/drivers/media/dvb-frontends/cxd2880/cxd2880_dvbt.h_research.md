# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_dvbt.h

## Purpose
Defines DVB-T modulation metadata used by CXD2880 monitor and tuning code.

## Important APIs/Data Structures
Enums cover DVB-T constellation, hierarchy, code rates, guard intervals, FFT modes, and HP/LP profile selection. `struct cxd2880_dvbt_tpsinfo` stores decoded TPS information including constellation, hierarchy, HP/LP rates, guard, mode, frame number, length indicator, cell ID, and reserved bits.

## Control Flow
The header itself has no runtime flow. DVB-T tune parameters select HP or LP profile, and monitor functions populate `cxd2880_dvbt_tpsinfo` from demodulator registers after TPS lock.

## Dependencies
Includes `cxd2880_common.h` for fixed-width kernel types.

## Integration Points
`cxd2880_tnrdmd_dvbt.h` uses `enum cxd2880_dvbt_profile`; `cxd2880_tnrdmd_dvbt_mon.h` exposes TPS and mode/guard monitor functions using these types.

## Risks
Reserved enum values are representable and must be rejected by calculations such as SSI reference-table indexing. Incorrect TPS interpretation affects reported frontend parameters and signal quality.

## Test/Build Signals
Build checks are monitor/tune prototypes resolving these types. Runtime validation should inspect `get_frontend`-style DVB-T parameters and SSI/SNR reports across modulation and code-rate combinations.
