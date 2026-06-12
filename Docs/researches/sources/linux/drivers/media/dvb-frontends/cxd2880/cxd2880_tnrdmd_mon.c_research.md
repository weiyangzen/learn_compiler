# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_mon.c

## Purpose
Implements common CXD2880 monitor helpers shared by DVB-T and DVB-T2 paths: RF level and internal CPU status.

## Important APIs/Data Structures
`cxd2880_tnrdmd_mon_rf_lvl()` reads and scales RF level, optionally applying the `rf_lvl_cmpstn` callback stored in `struct cxd2880_tnrdmd`. Sub variant reads the diversity sub branch. `cxd2880_tnrdmd_mon_internal_cpu_status()` and sub variant read internal CPU status registers.

## Control Flow
RF level monitor validates active state, selects demod/system banks, triggers an RF level sequence, waits 2-3 ms, checks CPU/status bytes, reads signed 11-bit RF data, scales by 125, restores a demod register, and applies compensation if configured. CPU status simply reads two bytes from system bank `0x1a`.

## Dependencies
Depends on `cxd2880_common.h`, `cxd2880_tnrdmd_mon.h`, register I/O callbacks, signed conversion, and delays from common includes.

## Integration Points
DVB-T/T2 SSI calculations call RF level. Integration init polls CPU status through the core status wrapper.

## Risks
RF monitor is active-state only and can fail if status bytes are nonzero. Compensation callbacks can alter measurement output or return errors.

## Test/Build Signals
Build validates common monitor symbols. Runtime tests should check RF level readback, compensation callback behavior, sub-branch access, and init CPU status polling.
