# Research: sources/linux/arch/arm/common/sharpsl_param.c

## Purpose
Copies manufacture-time hardware parameters for Sharp SL devices out of a bootloader-populated memory area before the kernel overwrites it, then exposes the normalized data through a global struct.

## Important APIs/data structures
- `struct sharpsl_param_info sharpsl_param`: exported global parameter block.
- `sharpsl_save_param()`: one-shot copy/validation routine.
- Magic constants `COMADJ_MAGIC`, `UUID_MAGIC`, `TOUCH_MAGIC`, `AD_MAGIC`, `PHAD_MAGIC`.

## Control flow
`sharpsl_save_param()` maps the architecture-specific parameter base, copies the entire parameter block into `sharpsl_param`, and validates several subfields by checking keyword magic values. Invalid sections are replaced with sentinel `-1` values so downstream drivers can distinguish missing data from valid tuning values.

## Dependencies
Depends on `asm/mach/sharpsl_param.h` for the struct definition and on architecture-specific address translation: raw pointer use on SA1100, `__va()` on other builds.

## Integration points
Intended for early-board code and downstream Sharp device drivers that need LCD, touch, UUID, or analog calibration data. The exported `sharpsl_param` global is the stable handoff point.

## Risks
It trusts a fixed physical/virtual bootloader handoff address and has no bounds or checksum validation beyond per-field magic tags. A wrong mapping or stale firmware format would silently produce partial sentinel defaults.

## Test/build signals
Build is trivial and module metadata is limited to the export. Runtime signal is that downstream drivers observe populated or sentinel-adjusted fields in `sharpsl_param`.
