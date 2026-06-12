# Research: sources/linux/drivers/platform/chrome/Makefile

## Purpose
This Makefile maps ChromeOS platform Kconfig symbols to object files and composite objects. It builds standalone ChromeOS helpers, Chrome EC bus transports, EC child devices, Type-C aggregates, sensorhub aggregates, and KUnit protocol tests.

## Important APIs/Data Structures
The file sets include paths for trace-related objects, then uses `obj-$(CONFIG_...)` assignments. Composite objects include `cros_ec_lpcs-objs := cros_ec_lpc.o cros_ec_lpc_mec.o`, `cros-ec-typec-objs`, `cros-ec-proto-objs`, `cros-ec-sensorhub-objs`, and `cros_kunit_proto_test-objs`.

## Control Flow
Kbuild appends individual or composite objects according to enabled Kconfig symbols. `CONFIG_CROS_EC_TYPEC_ALTMODES` conditionally adds `cros_typec_altmode.o` to the Type-C aggregate. The Wilco EC subdirectory is entered when `CONFIG_WILCO_EC` is enabled.

## Dependencies
All dependency decisions are declared in `drivers/platform/chrome/Kconfig`; this Makefile assumes enabled symbols are valid. It depends on source files in the Chrome platform directory and its `wilco_ec/` child directory.

## Integration Points
The files researched in this work item are compiled through this Makefile. In particular, `cros_ec_lpc.c` and `cros_ec_lpc_mec.c` are linked together as the `cros_ec_lpcs` module/object.

## Risks
Composite object naming must stay aligned with module names and source splits. Conditional Type-C altmode inclusion means partial feature builds depend on both Kconfig and Makefile consistency. Missing trace include flags would affect generated trace header users.

## Test/Build Signals
Builds with each `CONFIG_CHROMEOS_*` and `CONFIG_CROS_*` symbol set to `m` or `y` validate object routing. The KUnit protocol-test object mapping is the explicit test-build path in this file.
