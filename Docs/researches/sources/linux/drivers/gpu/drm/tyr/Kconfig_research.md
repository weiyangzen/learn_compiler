# Research: sources/linux/drivers/gpu/drm/tyr/Kconfig

## Purpose
Declares the experimental Rust DRM Tyr driver configuration symbol.

## Important APIs and Data Structures
Defines `DRM_TYR` as a tristate named `DRM Support for Arm Mali CSF GPUs in Rust`. It depends on DRM built-in, Rust, supported ARM architectures or compile test, non-`GENERIC_ATOMIC64`, and common clock support.

## Control Flow
When dependencies are satisfied and the symbol is enabled, the local Makefile builds the Rust module object `tyr.o`.

## Dependencies
Requires `DRM=y`, `RUST`, `ARM || ARM64 || COMPILE_TEST`, `!GENERIC_ATOMIC64`, and `COMMON_CLK`. The atomic64 exclusion notes an IOMMU LPAE constraint.

## Integration Points
Controls compilation of the Rust files in `sources/linux/drivers/gpu/drm/tyr/` through the local Makefile.

## Risks
The strict built-in DRM dependency can make module combinations unavailable. Rust and architecture constraints limit build coverage.

## Test and Build Signals
A successful signal is Kconfig visibility under the dependency set and Kbuild compiling `tyr.o` from the Rust entry point.
