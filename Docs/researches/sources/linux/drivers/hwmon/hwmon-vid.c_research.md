# Research: sources/linux/drivers/hwmon/hwmon-vid.c

## Purpose

This helper module converts raw CPU VID register codes to millivolt values and determines the appropriate VRM/VRD table for the boot CPU. It is used by legacy hwmon drivers that expose CPU VID readings.

## Important APIs/Data Structures

- `vid_from_reg(int val, u8 vrm)` is exported and implements conversion tables for Intel VRM/VRD variants, AMD K8/NPT/family 10h-15h variants, and VIA/Pentium mobile variants.
- `struct vrm_model` maps CPU vendor, family, model range, stepping limit, and VRM type.
- `vid_which_vrm()` is exported and returns the selected VRM type based on `cpu_data(0)` on x86 or zero on non-x86.
- `get_via_model_d_vrm()` reads VIA MSRs to resolve ambiguous model-D VID tables.

## Control Flow

- Callers pass raw VID and a VRM code into `vid_from_reg()`, which masks the code, applies table-specific formulas, and returns millivolts or zero for invalid/unsupported codes.
- On x86, `vid_which_vrm()` rejects CPU families below 6, searches `vrm_models`, resolves the VIA special case, and logs if no VRM is known.
- On non-x86, `vid_which_vrm()` logs that the VRM version is unknown and returns zero.

## Dependencies

- Kernel module and hwmon VID headers.
- x86 CPU metadata and MSR reads when `CONFIG_X86` is enabled.
- Exported symbols are intended for other hwmon drivers.

## Integration Points

- Legacy drivers such as GL520SM can call `vid_which_vrm()` during initialization and `vid_from_reg()` when presenting `cpu0_vid`.
- Unsupported or invalid VID values report zero rather than errno.
- Warning/info messages help diagnose unknown VRM selections.

## Risks

- CPU model tables are heuristic and stale by nature; unsupported CPUs return zero even if a usable VID table exists.
- VIA model-D resolution reads MSRs and depends on brand/VID semantics.
- Some conversions use rounded microvolt arithmetic to return millivolts, so exact datasheet values may lose sub-millivolt precision.
- The checked-out source contains an apparent extra closing brace in the VIA helper region, which is a build-risk signal for this snapshot.

## Test/Build Signals

- Build should verify exported `vid_from_reg` and `vid_which_vrm` for x86 and non-x86 configurations.
- Unit-style checks can cover invalid VID codes, VRM 8.x/9.x/10/11, AMD variants 24/25/26, and mobile variants 13/14/17.
- CPU-detection tests should validate known vendor/family/model mappings and the unknown-CPU log path.
- Snapshot build should catch the apparent brace imbalance before runtime testing.
