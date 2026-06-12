# Research: sources/linux/drivers/clk/sprd/Kconfig

## Purpose
This Kconfig file exposes the Spreadtrum/Unisoc clock subsystem and its SoC-specific drivers to the kernel build system. It is the feature gate that decides whether the reusable SPRD clock framework and the SC9860/SC9863A/UMS512 top-level drivers are compiled.

## Important APIs/Data Structures
There are no runtime APIs here; the important structures are Kconfig symbols: `SPRD_COMMON_CLK`, `SPRD_SC9860_CLK`, `SPRD_SC9863A_CLK`, and `SPRD_UMS512_CLK`. `SPRD_COMMON_CLK` also `select`s `REGMAP_MMIO`, which is a key infrastructure dependency for the C sources in this directory.

## Control Flow
Build-time control starts with `SPRD_COMMON_CLK`, which depends on `ARCH_SPRD || COMPILE_TEST` and defaults on for native SPRD builds. The SoC-specific entries are nested under `if SPRD_COMMON_CLK`, so enabling any SC986x driver implicitly requires the common framework. Each SoC driver is additionally gated on `(ARM64 && ARCH_SPRD) || COMPILE_TEST`.

## Dependencies
The direct dependency chain is Kconfig-only: architecture selection, `COMPILE_TEST`, and `REGMAP_MMIO`. Indirectly, these symbols govern whether the object lists in `Makefile` are active and whether the runtime code can expect regmap-backed MMIO support.

## Integration Points
This file integrates with `drivers/clk/Kconfig` inclusion flow and with the local `Makefile` via symbol names. The help text for `SPRD_SC9863A_CLK` and `SPRD_UMS512_CLK` documents the intended device-tree-visible clock controllers that the runtime drivers will register.

## Risks
Misconfigured defaults can quietly exclude needed clocks from a platform build. Because `SPRD_COMMON_CLK` defaults on for `ARCH_SPRD`, downstream integrators may assume all SoC drivers are present even though each one still needs its own symbol. `COMPILE_TEST` broadens build coverage but can mask missing runtime dependencies until hardware boot.

## Test/Build Signals
The primary signal is whether the correct objects are selected in the build when these symbols are toggled. `COMPILE_TEST` support is explicitly a build-validation path. There are no runtime checks here, but successful linkage of `clk-sprd.o` and the SoC driver objects is the expected outcome when symbols are enabled.
