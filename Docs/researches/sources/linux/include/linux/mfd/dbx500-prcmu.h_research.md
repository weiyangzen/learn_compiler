# Research: sources/linux/include/linux/mfd/dbx500-prcmu.h

## Purpose
This header is the SoC-family PRCMU abstraction for ST-Ericsson DBx500/Ux500 platforms. It exposes common wakeup, power-domain, clock, OPP, reset, watchdog, ABB, and QoS interfaces while delegating DB8500 implementations to `db8500-prcmu.h`.

## Important APIs/Data Structures
Important definitions include wakeup indices and `PRCMU_WAKEUP()`, EPOD IDs and states, clock-output source IDs, watchdog IDs, APE/ARM/DDR OPP enums, `struct prcmu_fw_version`, ESRAM deep-sleep states, and QoS class IDs. Many static inline APIs wrap DB8500 functions under `CONFIG_UX500_SOC_DB8500`; otherwise stubs return defaults.

## Control Flow
Consumer flow goes through generic `prcmu_*` functions. On DB8500 builds these wrappers forward to `db8500_prcmu_*`; on other builds they become no-op or default-return stubs. Helper `prcmu_set` and `prcmu_clear` perform masked register updates.

## Dependencies
The header includes interrupt, notifier, error helpers, DBx500 clock ID bindings, and the DB8500 backend header.

## Integration Points
Clock drivers, power management, watchdogs, modem reset, ABB access, and platform firmware-version discovery integrate through this abstraction rather than directly binding to DB8500 names.

## Risks
No-op stubs can make code compile while silently disabling firmware behavior on unsupported builds. EPOD IDs are unprefixed legacy macros, increasing collision risk. QoS helper stubs always succeed but do not enforce policy.

## Test/Build Signals
Build coverage should include DB8500 and non-DB8500 configs. Runtime signals include valid firmware version data, clock-rate changes, OPP transitions, wakeup mask programming, and reset/watchdog behavior on real hardware.
