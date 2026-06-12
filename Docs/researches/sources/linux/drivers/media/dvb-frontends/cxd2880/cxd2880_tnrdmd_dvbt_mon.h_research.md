# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt_mon.h

## Purpose
Declares the DVB-T monitor interface for CXD2880.

## Important APIs/Data Structures
APIs expose sync status, sub-branch sync status, mode/guard, carrier offset, TPS info, packet error number, spectrum sense, SNR, diversity SNR, sampling offset, sub sampling offset, SSI, and sub SSI. Outputs use `struct cxd2880_dvbt_tpsinfo`, DVB-T mode/guard enums, spectrum sense, and integer measurement units.

## Control Flow
The header defines no logic. Callers use these monitors after a successful DVB-T tune and active state; sub variants require a main diversity object.

## Dependencies
Includes `cxd2880_tnrdmd.h` and `cxd2880_dvbt.h`.

## Integration Points
Used by DVB-T lock checks, frontend statistics, and frontend parameter reporting.

## Risks
Callers must handle transient `-EAGAIN` from implementation when TPS or monitor counters are not ready. Passing sub-only objects to main APIs is invalid.

## Test/Build Signals
Compile validates declarations against implementation. Runtime signals include stable sync/TPS reporting and sane SNR/SSI/offset values after lock.
