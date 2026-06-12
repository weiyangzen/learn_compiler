# Research: sources/linux/drivers/usb/typec/ucsi/Makefile

## Purpose
This Makefile maps UCSI Kconfig symbols to kernel objects. It builds the common `typec_ucsi` object and conditionally includes optional helpers and platform transport drivers.

## Important APIs and Data Structures
The central object is `typec_ucsi.o`, built from `ucsi.o` and conditionally extended with `debugfs.o`, `trace.o`, `psy.o`, `displayport.o`, and `thunderbolt.o`. Separate module or built-in objects are selected for `ucsi_acpi.o`, `ucsi_ccg.o`, `ucsi_stm32g0.o`, `ucsi_glink.o`, `cros_ec_ucsi.o`, `ucsi_yoga_c630.o`, and `ucsi_huawei_gaokun.o`.

`CFLAGS_trace.o := -I$(src)` ensures trace header inclusion can resolve the local `TRACE_INCLUDE_PATH .` configuration.

## Control Flow
The Makefile uses Kbuild conditional assignments. `obj-$(CONFIG_TYPEC_UCSI)` controls the common core. `typec_ucsi-$(CONFIG_DEBUG_FS)` and `typec_ucsi-$(CONFIG_TRACING)` add optional instrumentation. `ifneq` checks for `CONFIG_POWER_SUPPLY`, `CONFIG_TYPEC_DP_ALTMODE`, and `CONFIG_TYPEC_TBT_ALTMODE` include helper modules whenever those subsystems are available.

## Dependencies
Dependencies come from Kconfig and from conditional subsystem symbols. `psy.o` depends on power-supply APIs, `displayport.o` on Type-C DisplayPort altmode APIs, and `thunderbolt.o` on Type-C Thunderbolt altmode APIs. Transport objects depend on their own Kconfig prerequisites.

## Integration Points
The object composition matches declarations in `ucsi.h`: when optional helpers are not built, inline stubs provide fallback behavior. The transport objects call into exported core symbols from `ucsi.o`, so building the core object is required for any front-end.

## Risks
Conditional inclusion must stay synchronized with `ucsi.h` stubs and Kconfig dependencies. Missing `trace.o` under tracing would break tracepoint definitions, while including optional helper objects without their subsystem symbols could cause compile or link failures.

## Test and Build Signals
Build signals are generated object lists and successful module creation for configured symbols. Useful checks include building with tracing/debugfs/power-supply/DP/TBT enabled and disabled to verify both real helper and stub paths compile.
