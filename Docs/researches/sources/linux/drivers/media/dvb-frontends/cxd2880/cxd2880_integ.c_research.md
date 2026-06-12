# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_integ.c

## Purpose
Provides integration-layer helpers for initialization sequencing and cancellation of long-running CXD2880 operations.

## Important APIs/Data Structures
`cxd2880_integ_init()` performs two-phase tuner-demod init. `cxd2880_integ_cancel()` sets `tnr_dmd->cancel`. `cxd2880_integ_check_cancellation()` returns `-ECANCELED` when that atomic flag is set.

## Control Flow
Initialization calls `cxd2880_tnrdmd_init1()`, then polls `cxd2880_tnrdmd_check_internal_cpu_status()` until the internal CPU reports completion or `CXD2880_TNRDMD_WAIT_INIT_TIMEOUT` elapses. It sleeps with `usleep_range()` between polls, then calls `cxd2880_tnrdmd_init2()`.

## Dependencies
Uses `<linux/ktime.h>`, errno helpers, the core tuner-demod API, monitor declarations, and constants from `cxd2880_integ.h`.

## Integration Points
This layer is typically called from the frontend attach/init path to hide hardware CPU startup details from the DVB frontend operations.

## Risks
Timeout handling depends on polling interval and hardware readiness. Cancellation is only effective where callers explicitly check the atomic flag.

## Test/Build Signals
Build validates links to core init and monitor functions. Runtime signals include successful init within 500 ms and correct timeout/cancel propagation under stalled hardware.
