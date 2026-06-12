# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd.c

## Purpose
Core tuner-demodulator control implementation for CXD2880. It creates single or diversity instances, initializes hardware, sequences common tune/sleep transitions, stores persistent configuration, controls GPIO/interrupt/TS output, and exposes chip/state helpers.

## Important APIs/Data Structures
Public functions mirror `cxd2880_tnrdmd.h`: create/diversity create, `init1/init2`, CPU-status checks, common tune setting phases, sleep, `set_cfg()`, GPIO access, interrupt read/clear, TS buffer clear, chip ID, saved register bits, scan mode, PID filter, RF compensation, LNA thresholds, TS pin/output, and register freeze. The main data structure is `struct cxd2880_tnrdmd` with state, system, bandwidth, clock, diversity, config memory, and callback fields.

## Control Flow
Creation zeroes state and sets defaults. `init1()` validates chip IDs, runs power/RF init phases, and handles main/sub diversity. `init2()` waits for internal CPU completion, finishes RF init, reloads saved config, and enters sleep. Common tune phase 1 sleeps current operation, switches DVB-T/T2 power mode, resets PLL, reloads config, applies frequency shifts, tunes both branches, and configures TS or PID output. Phase 2 starts demodulation and enables TS output. Sleep disables TS and runs system-specific sleep handlers.

## Dependencies
Depends on `cxd2880_io`, common helpers, DVB-T/T2 control headers, monitor functions, atomic cancellation, delays, and register sequence tables local to this file.

## Integration Points
DVB-T and DVB-T2 tune files call the common phases. Monitor files rely on `state/sys/bandwidth`. The frontend attach layer uses create/init/sleep/config APIs.

## Risks
Most APIs reject sub-only objects and invalid states; callers must maintain lifecycle order. Saved config memory is bounded by `CXD2880_TNRDMD_MAX_CFG_MEM_COUNT`. Partial register sequences can leave hardware requiring reinit.

## Test/Build Signals
Build should resolve all public symbols and system-specific sleep/tune calls. Hardware tests should cover init, sleep-active transitions, single vs diversity mode, TS output modes, GPIO, interrupt clearing, and saved config reload.
