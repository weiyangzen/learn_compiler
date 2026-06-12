# Research: sources/linux/drivers/platform/x86/intel/int3472/Makefile

## Purpose
This Makefile builds the INT3472 support into separate discrete, TPS68470, and common helper objects.

## Important APIs/Data Structures
`obj-$(CONFIG_INTEL_SKL_INT3472)` lists `intel_skl_int3472_discrete.o`, `intel_skl_int3472_tps68470.o`, and `intel_skl_int3472_common.o`. The discrete object includes `discrete.o`, `discrete_quirks.o`, `clk_and_regulator.o`, and `led.o`; the TPS68470 object includes `tps68470.o` and `tps68470_board_data.o`; common includes `common.o`.

## Control Flow
Kbuild links role-specific source files into their composite objects whenever `CONFIG_INTEL_SKL_INT3472` is enabled.

## Dependencies
The Makefile assumes exported namespaces between common helpers and the discrete/TPS68470 modules. Kconfig handles subsystem dependencies.

## Integration Points
The split mirrors runtime roles: shared ACPI helpers, discrete GPIO resource mapping, and TPS68470 MFD/board-data enumeration.

## Risks
Namespace and object grouping matter. A helper used across objects must live in the common object or be exported appropriately. Adding a new INT3472 role requires updating both object list and symbol exports.

## Test/Build Signals
Build should produce all three composite objects with no unresolved INT3472 helper symbols. Module-load tests should confirm namespace imports for `INTEL_INT3472` and `INTEL_INT3472_DISCRETE`.
