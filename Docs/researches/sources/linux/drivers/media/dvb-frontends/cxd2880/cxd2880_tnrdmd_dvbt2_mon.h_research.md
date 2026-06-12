# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2_mon.h

## Purpose
Declares the DVB-T2 monitor interface for CXD2880.

## Important APIs/Data Structures
APIs expose sync status, carrier offset, L1-pre, version, OFDM, data PLP list, active PLP, PLP error, L1 change/post, BB header, in-band B TS rate, spectrum sense, SNR, packet error number, sampling offset, QAM, code rate, profile, and SSI. Types come from `cxd2880_tnrdmd.h` and `cxd2880_dvbt2.h`.

## Control Flow
No implementation is present. Callers use these functions only after DVB-T2 tune activation; many outputs are only valid after sync and L1-post readiness.

## Dependencies
Includes the tuner-demod core and DVB-T2 metadata headers.

## Integration Points
This header is consumed by frontend statistics, frontend parameter reporting, and DVB-T2 tune helpers requiring OFDM/profile/L1 status.

## Risks
The interface exposes many raw protocol concepts; callers must handle `-EAGAIN` and reserved/unknown enum outputs. Sub-branch functions require diversity main objects.

## Test/Build Signals
Compile coverage ensures monitor declarations match implementations. Runtime validation should compare reported DVB-T2 parameters against known broadcast/service configuration.
