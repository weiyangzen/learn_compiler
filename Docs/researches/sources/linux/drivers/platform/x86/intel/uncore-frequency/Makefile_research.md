# Research: sources/linux/drivers/platform/x86/intel/uncore-frequency/Makefile

## Purpose
Builds Intel uncore frequency control objects based on Kconfig selections.

## Important APIs/Data Structures
Defines `intel-uncore-frequency` from `uncore-frequency.o`, `intel-uncore-frequency-common` from `uncore-frequency-common.o`, and `intel-uncore-frequency-tpmi` from `uncore-frequency-tpmi.o`.

## Control Flow
Kbuild includes legacy and common modules when `CONFIG_INTEL_UNCORE_FREQ_CONTROL` is enabled, and includes the TPMI module when `CONFIG_INTEL_UNCORE_FREQ_CONTROL_TPMI` is enabled.

## Dependencies
Depends on Kconfig symbols and on common helper exports used by the backend-specific uncore frequency drivers.

## Integration Points
The common module supplies sysfs registration helpers, while backend modules provide read/write operations for MSR or TPMI hardware paths.

## Risks
Common code is a separate module/object, so backend drivers require its symbols to be available. Kconfig selection must keep backend and common objects aligned.

## Test/Build Signals
Build output should include the selected `intel-uncore-frequency*` objects. Modpost catches missing common exports or backend references.
