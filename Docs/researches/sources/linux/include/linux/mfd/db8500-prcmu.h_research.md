# Research: sources/linux/include/linux/mfd/db8500-prcmu.h

## Purpose
This header defines the DB8500 PRCMU firmware-facing API and firmware protocol values. It covers AP power states, ROM code handshakes, DVFS states, hardware accelerator power policies, autonomous power management, watchdogs, clocks, ABB accesses, resets, OPPs, and raw PRCMU register access.

## Important APIs/Data Structures
Key data includes many protocol enums (`romcode_write`, `romcode_read`, `ap_pwrst`, `ap_pwrst_trans`, `ap_pwrsttr_status`, `mbox_to_arm_err`, `hw_acc`, `prcmu_power_status`) and `struct prcmu_auto_pm_config`. Exported functions include `db8500_prcmu_set_power_state`, `db8500_prcmu_set_epod`, clock/OPP helpers, watchdog helpers, ABB read/write, wakeup control, reset, and raw read/write/update APIs.

## Control Flow
With `CONFIG_MFD_DB8500_PRCMU`, callers issue synchronous firmware commands through these functions. Without the config, inline stubs return conservative defaults or `-ENOSYS` for ABB I/O. Power flows commonly set wakeups, request power state, then query the result.

## Dependencies
The header uses interrupt and bit operation definitions and depends on DBx500 OPP constants from the wrapper header that includes it.

## Integration Points
It is the DB8500-specific backend for `dbx500-prcmu.h`. CPU idle, cpufreq/OPP, clocks, watchdog, regulator/power-domain, USB wakeup, and platform reset code integrate through it.

## Risks
Several enum comments preserve old names and deprecated paths; mixing deprecated hardware-accelerator controls with regulator APIs can conflict. Stub returns can hide missing PRCMU support during non-DB8500 builds.

## Test/Build Signals
Build signals are both configured and stubbed builds compiling. Runtime signals include successful OPP transitions, valid firmware version reads, watchdog operations, wakeup/resume success, and meaningful power-state result codes.
