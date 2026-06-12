# Research: sources/linux/drivers/firmware/arm_scmi/quirks.h

## Purpose
`quirks.h` exposes the SCMI quirk static-key interface to the rest of the SCMI stack while compiling to no-op helpers when quirk support is disabled.

## Important APIs/Data Structures
`DECLARE_SCMI_QUIRK(name)` declares a static key when `CONFIG_ARM_SCMI_QUIRKS` is enabled.

`SCMI_QUIRK(name, block)` executes the supplied code block only when the corresponding static branch is enabled. In disabled builds, the block remains syntactically compiled in an `if (0)` path.

`scmi_quirks_initialize()` and `scmi_quirks_enable()` are real functions in quirk-enabled builds and inline no-ops otherwise.

The declared quirks are `clock_rates_triplet_out_of_spec` and `perf_level_get_fc_force`.

## Control Flow
Protocol or core code includes this header, declares quirk keys through the global declarations, and wraps local fixup logic in `SCMI_QUIRK()`. The macro either gates execution on `static_branch_unlikely()` or compiles the block out depending on configuration.

## Dependencies
The enabled path depends on `linux/static_key.h` and `struct device` from kernel headers. The declarations must stay synchronized with quirk definitions in `quirks.c`.

## Integration Points
This header is the direct integration point for SCMI files that need conditional firmware fixups. It also provides configuration-independent call sites for SCMI core initialization by offering no-op functions when quirks are unavailable.

## Risks
The declarations must match `quirks.c`; a missing declaration prevents call sites from referencing a quirk key, while a missing definition causes link failures in enabled builds. The disabled macro still type-checks enough code to catch many syntax issues, but dead-code paths can hide runtime assumptions.

## Test/Build Signals
Build both `CONFIG_ARM_SCMI_QUIRKS=y` and `CONFIG_ARM_SCMI_QUIRKS=n` configurations. Enabled builds should link static keys from `quirks.c`; disabled builds should not require quirk object code.
