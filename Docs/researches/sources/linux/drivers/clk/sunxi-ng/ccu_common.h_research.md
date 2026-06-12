# Research: sources/linux/drivers/clk/sunxi-ng/ccu_common.h

## Purpose
This header defines the shared metadata structures and feature flags used by all modern SUNXI CCU clock classes and registration code.

## Important APIs/Data Structures
- Feature bits such as `CCU_FEATURE_FRACTIONAL`, `CCU_FEATURE_FIXED_PREDIV`, `CCU_FEATURE_LOCK_REG`, `CCU_FEATURE_MMC_TIMING_SWITCH`, `CCU_FEATURE_SIGMA_DELTA_MOD`, `CCU_FEATURE_CLOSEST_RATE`, `CCU_FEATURE_DUAL_DIV`, and `CCU_FEATURE_UPDATE_BIT`.
- `CCU_MMC_NEW_TIMING_MODE` and `CCU_SUNXI_UPDATE_BIT` encode special register bits used by helper code.
- `struct ccu_common` carries `base`, `reg`, optional `lock_reg`, predivider metadata, rate limits, feature bits, shared lock pointer, and embedded `clk_hw`.
- `struct sunxi_ccu_desc` packages clock arrays and reset maps for registration.
- `struct ccu_pll_nb` defines the notifier payload used for PLL recovery.

## Control Flow
- No executable control flow lives here, but nearly every helper implementation reads or writes fields defined in `struct ccu_common`.
- `hw_to_ccu_common()` is the common downcast entry point from framework `clk_hw` to CCU-specific state.

## Dependencies
- Linux compiler and clock-provider headers.
- Forward-declared `struct device_node` for registration APIs.

## Integration Points
- Included by almost every `sunxi-ng` helper and SoC-specific CCU implementation.
- Acts as the contract between per-clock `clk_ops`, generic registration, notifier support, and MMC timing helpers.

## Risks
- Feature-bit combinations drive many subtle branches in helper code; inconsistent initialization in macro-generated objects can produce surprising behavior.
- `min_rate`/`max_rate` exist both in `struct ccu_common` and some specialized clock structs, so maintainers must track which layer is consulted by which helper.

## Test/Build Signals
- Build signal is widespread successful inclusion across all CCU helper modules.
- Runtime signal is indirect: correct interpretation of feature bits across divider, mux, PLL, and reset helpers.
