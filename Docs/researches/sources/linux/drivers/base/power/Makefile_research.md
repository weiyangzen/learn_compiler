# Research: sources/linux/drivers/base/power/Makefile

## Purpose
This makefile declares which driver-core power-management translation units are built for a given kernel configuration and enables debug logging for this directory when driver debugging is turned on.

## Important APIs/Data Structures
- `obj-$(CONFIG_PM) += sysfs.o generic_ops.o common.o qos.o runtime.o wakeirq.o`
- `obj-$(CONFIG_PM_SLEEP) += main.o wakeup.o wakeup_stats.o`
- `obj-$(CONFIG_PM_TRACE_RTC) += trace.o`
- `obj-$(CONFIG_HAVE_CLK) += clock_ops.o`
- `obj-$(CONFIG_PM_QOS_KUNIT_TEST) += qos-test.o`
- `obj-$(CONFIG_PM_RUNTIME_KUNIT_TEST) += runtime-test.o`
- `ccflags-$(CONFIG_DEBUG_DRIVER) := -DDEBUG`

## Control Flow
- Kbuild includes or excludes object files based entirely on Kconfig symbols.
- Core runtime PM and PM QoS infrastructure is present with `CONFIG_PM`.
- System-sleep orchestration in `main.c` is only compiled when `CONFIG_PM_SLEEP` is enabled.
- Clock-PM support is isolated behind `CONFIG_HAVE_CLK`.
- KUnit coverage for PM QoS and runtime PM is opt-in through dedicated test config symbols.
- Debug logging in this directory is enabled by adding `-DDEBUG` when `CONFIG_DEBUG_DRIVER` is set.

## Dependencies
- Kbuild/Kconfig infrastructure.
- The listed object files in `drivers/base/power/`.
- Configuration symbols spanning generic PM, sleep states, RTC tracing, clock framework presence, and KUnit.

## Integration Points
- This file is the build-time fan-in point for the driver-core PM subsystem.
- It determines whether the test files `qos-test.c` and `runtime-test.c` are linked into KUnit builds.
- It also controls whether `clock_ops.c` participates in the build even if the source exists in the tree.

## Risks
- Misconfigured object lists would silently drop core PM behavior or tests from a build.
- `CONFIG_PM_SLEEP` gates `main.c`; builds without it still get runtime PM pieces, so cross-file assumptions must respect that split.
- The `DEBUG` define changes logging behavior directory-wide and can affect timing-sensitive debug expectations.

## Test/Build Signals
- The strongest signals are build outputs:
  object inclusion/exclusion under different `.config` combinations.
- KUnit coverage depends directly on enabling `CONFIG_PM_QOS_KUNIT_TEST` and `CONFIG_PM_RUNTIME_KUNIT_TEST`.
- A matrix covering `CONFIG_PM`, `CONFIG_PM_SLEEP`, `CONFIG_HAVE_CLK`, and the KUnit toggles exercises nearly all build branching in this file.
