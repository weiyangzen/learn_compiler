# Research: sources/linux/tools/testing/selftests/proc/Makefile

## Purpose
Build recipe for the procfs selftest directory, enumerating generated proc test programs and applying common CFLAGS.

## Important APIs/Data Structures
Important make variables/rules: `CFLAGS` = `-Wall -O2 -Wno-unused-function`; `CFLAGS` = `$(TOOLS_INCLUDES)`; `TEST_GEN_PROGS` = `TEST_GEN_PROGS += fd-001-lookup`; `TEST_GEN_PROGS` = `fd-002-posix-eq`; `TEST_GEN_PROGS` = `fd-003-kthread`; `TEST_GEN_PROGS` = `proc-2-is-kthread`; `TEST_GEN_PROGS` = `proc-loadavg-001`; `TEST_GEN_PROGS` = `proc-maps-race`; `TEST_GEN_PROGS` = `proc-net-dev-lseek`; `TEST_GEN_PROGS` = `proc-empty-vm`.

## Control Flow
Make expands the listed variables, builds or installs the named generated programs/scripts, and delegates common targets to the included selftest make infrastructure.

## Dependencies
procfs runtime files, namespace support and privileges, mount/new-mount API support, pthread support.

## Integration Points
Integrated into the procfs selftest suite built by `tools/testing/selftests/proc/Makefile`, targeting procfs ABI and namespace-sensitive behavior.

## Risks
namespace and mount operations are privilege- and kernel-config-sensitive; procfs formatting changes can break exact string comparisons.

## Test/Build Signals
Build signal is successful make expansion of the listed test programs/files and inclusion of the shared selftest rules. Runtime signals come from the programs or scripts this recipe registers.
