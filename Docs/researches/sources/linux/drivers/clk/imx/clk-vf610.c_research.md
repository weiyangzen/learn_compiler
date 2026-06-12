# Research: sources/linux/drivers/clk/imx/clk-vf610.c

## Purpose
This file is the VF610 SoC clock-controller description for the i.MX common clock stack. It maps the VF610 CCM and ANATOP register blocks, instantiates the full clock tree described by `vf610-clock.h`, assigns initial parents and rates for important branches, and publishes a onecell provider for all VF610 consumers.

## Important APIs and data structures
- `static struct clk *clk[VF610_CLK_END]` is the master array indexed by the VF610 DT binding IDs.
- `vf610_clocks_init()` is the only real entry point; it is registered through `CLK_OF_DECLARE`.
- `vf610_get_fixed_clock()` resolves board-provided fixed clocks and falls back to `imx_obtain_fixed_clock()`.
- `vf610_clk_suspend()` and `vf610_clk_resume()` save and restore CCM register state through a `syscore` handler.
- The file relies heavily on helper constructors from `drivers/clk/imx/clk.h`, especially mux, divider, gate, fixed-factor, PLLv3, and PFD registration helpers.

## Control flow
- Early boot calls `vf610_clocks_init()` for `fsl,vf610-ccm`.
- The function creates base fixed clocks, maps ANATOP and CCM MMIO regions, then builds the tree in layers: PLL bypass muxes, PLL outputs, PFDs, top-level bus selectors, peripheral selectors, dividers, and gates.
- After bulk registration, `imx_check_clocks()` logs failed registrations without aborting the rest of the tree.
- The driver then applies policy: forces PLL bypass parents to the PLL outputs, seeds QSPI divider chains, selects `audio_ext` for SAI clocks, and enables a small set of critical clocks from `clks_init_on`.
- Finally it registers a `syscore` save/restore hook and exports the `clk_onecell_data` provider.

## Dependencies
- Linux common clock framework and OF clock-provider support.
- VF610 clock IDs from `dt-bindings/clock/vf610-clock.h`.
- Shared i.MX helpers and global lock from `drivers/clk/imx/clk.c` and `clk.h`.
- Syscore suspend/resume infrastructure.

## Integration points
- Compatible string: `fsl,vf610-ccm`.
- Looks up `fsl,vf610-anatop` separately to obtain PLL/PFD control registers.
- Consumes fixed input clocks by name from DT: `sxosc`, `fxosc`, `audio_ext`, `enet_ext`, and `anaclk1`.
- Exports all clocks via `of_clk_add_provider(..., of_clk_src_onecell_get, ...)`.

## Risks
- Initialization is almost entirely side-effect based; failed individual clock registrations are only logged, so later parent/rate operations may act on error pointers if the tree shape changes unexpectedly.
- Several clocks are force-configured at init time, which is convenient for legacy DT compatibility but can hide board-specific clocking mistakes.
- The suspend path restores only selected CCM state, not ANATOP PLL registers, so correctness depends on hardware retention expectations.

## Test/build signals
- Build signal is successful compilation against the VF610 binding enum and i.MX helper APIs.
- Runtime signal is successful `CLK_OF_DECLARE` initialization, provider registration, and absence of `imx_check_clocks()` errors.
- Suspend/resume validation should confirm restored CCM divider/mux/gate state and continued operation of always-on clocks like DDR, DAP, and WKPU.
