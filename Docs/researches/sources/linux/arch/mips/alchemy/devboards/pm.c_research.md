# Research: sources/linux/arch/mips/alchemy/devboards/pm.c

## Purpose
This file provides an example suspend interface for Alchemy development boards. It adds `/sys/power/db1x/*` controls that let userspace choose wake sources, program a timer wakeup, and inspect the last wake cause while wiring those settings into the platform suspend callbacks.

## Important APIs/Data Structures
- State variables: `db1x_pm_sleep_secs`, `db1x_pm_wakemsk`, and `db1x_pm_last_wakesrc`.
- Suspend callbacks collected in `db1x_pm_ops`: `begin`, `enter`, and `end`.
- Sysfs glue: `db1x_pmattr_show()`, `db1x_pmattr_store()`, and the attribute group `db1x_pmattr_group`.
- `pm_init()` installs suspend ops and creates the sysfs group.

## Control Flow
Userspace writes sysfs attributes to build a wake mask and optional timer timeout. During suspend, `db1x_pm_begin()` rejects entry if no wake source is enabled. `db1x_pm_enter()` snapshots relevant CPLD registers, disables LEDs, enables GPIO wake capability, clears and programs the SYS wake registers, sets `TOYMATCH2` if timer wakeup is requested, and calls `au_sleep()`. After resume it restores CPLD state and re-enables interrupt-related CPLD registers. `db1x_pm_end()` captures the wake source from `SYS_WAKESRC`, clears wake state, and leaves the result available through sysfs.

## Dependencies
- Linux suspend core, kobject/sysfs APIs, and late initcalls.
- Alchemy SYS register accessors, GPIO wakeup support, and sleep entry routine.
- BCSR accessors for board LEDs and interrupt-mask restoration.

## Integration Points
This is optional board-level PM glue compiled only when `CONFIG_PM` is enabled. It sits above the low-level sleep assembly and below userspace policy, exposing a simple interface for validation or demos.

## Risks
- The interface is board-oriented and not generic Linux PM policy; it can conflict with more sophisticated userspace power managers.
- Restoring CPLD state assumes a bounded register set and board family conventions.
- Wake mask filtering (`l & 0x0000003f`) only preserves specific wake sources, which may surprise callers.

## Test/Build Signals
- Build is gated by `CONFIG_PM`.
- Runtime signals include creation of `/sys/power/db1x`, successful suspend-to-RAM entry, and accurate `wakesrc` reporting after resume.
