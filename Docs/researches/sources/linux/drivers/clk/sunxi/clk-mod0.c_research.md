# Research: sources/linux/drivers/clk/sunxi/clk-mod0.c

## Purpose
This file implements several legacy clocks built on the factor-clock helper: A10 `mod0`, A80 `mod0`, A13 `mbus`, and MMC clocks with companion phase outputs.

## Important APIs/Data Structures
- `sun4i_a10_get_mod0_factors()` computes the `m` and `p` values for MOD0-style divide-only clocks.
- `sun4i_a10_mod0_config`, `sun4i_a10_mod0_data`, and `sun9i_a80_mod0_data` parameterize the generic factor-clock helper.
- `sun4i_a10_mod0_setup()` and `sun4i_a10_mod0_clk_probe()` support both early OF and platform-driver registration for the A10 mod0 clock.
- `struct mmc_phase`, `mmc_get_phase()`, and `mmc_set_phase()` implement phase companion clocks for MMC.
- `sunxi_mmc_setup()` registers a onecell provider containing the main factor clock and two phase clocks.

## Control Flow
- MOD0 setup paths map registers and delegate registration to `sunxi_factors_register()` or `..._critical()`.
- `sun4i_a10_mod0_clk_probe()` exists because some nodes instantiated through MFD do not yet have resources during `CLK_OF_DECLARE_DRIVER` time.
- MMC setup registers the main factor clock first, then two custom `clk_hw` phase clocks at offsets 8 and 20, and finally publishes a onecell provider.
- MMC phase get/set logic derives degree steps from the ratio between the MMC clock and its parent PLL.

## Dependencies
- Linux clock/provider, MMIO, OF-address, platform-device, and slab helpers.
- Local `clk-factors.h`.

## Integration Points
- Bridges the generic factor-clock subsystem to multiple legacy clock node types.
- Supports both early OF-only registration and later platform probing depending on the hardware instantiation model.
- MMC consumers rely on the onecell provider shape: main module clock plus sample/output phase clocks.

## Risks
- Resource availability differs between early OF and platform-driver contexts, which is why the A10 mod0 path has two registration styles.
- MMC phase behavior is quantized by the active divider ratio and assumes a very specific parent/grandparent topology.
- The code tolerates some individual phase clock registration failures by continuing, which can leave partial MMC provider capability.

## Test/Build Signals
- Build signal is clean compilation of both factor-clock and custom phase logic plus the built-in platform driver.
- Runtime signals are successful registration for mod0/mbus/MMC nodes and correct MMC phase control.
