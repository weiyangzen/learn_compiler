# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun20i-d1.c

## Purpose
This is the main CCU driver for Allwinner D1/R528/T113. It defines the SoC’s primary PLLs, bus roots, module clocks, media clocks, fanout clocks, reset map, and probe-time hardware conditioning needed before generic CCU registration is safe.

## Important APIs/data structures
- Clock descriptions span multiple CCU types: `ccu_mult`, `ccu_nkmp`, `ccu_nm`, divider/mux/gate macros, and fixed-factor derivative clocks.
- Key roots include `pll_cpux_clk`, `pll_ddr0_clk`, `pll_periph0_*`, `pll_video*`, `pll_audio*`, `cpux_clk`, `psi_ahb_clk`, and `mbus_clk`.
- Export tables `sun20i_d1_ccu_clks`, `sun20i_d1_hw_clks`, and `sun20i_d1_ccu_resets` define the provider surface.
- `sun20i_d1_riscv_nb` is a mux notifier used during CPU/RISC-V parent transitions.

## Control flow
Most of the file is declarative clock topology. The active flow is in `sun20i_d1_ccu_probe()`:
1. Map the MMIO resource.
2. Enable common PLL control bits across `pll_regs`.
3. Force hardware-specific safe values: CPU PLL factor M to zero, video PLL output divider to zero, audio0 `m1/m0` to zero, and fanout-27M factor N to zero.
4. Register clocks/resets with `devm_sunxi_ccu_probe()`.
5. Register a mux notifier so CPU/RISC-V reparenting is handled during PLL rate changes.

## Dependencies
The driver depends on the SUNXI CCU framework (`ccu_common`, reset support, and many factor-specific helpers), the generic clock framework, platform MMIO helpers, `../clk.h`, and local indices from `ccu-sun20i-d1.h`.

## Integration points
Integration is through the device-tree compatible `allwinner,sun20i-d1-ccu`, the onecell provider indexed by dt-binding IDs, reset-controller export, and notifier hooks used to coordinate safe parent switching during rate changes.

## Risks
This file encodes several hardware workarounds and undocumented or partially modeled behaviors. If probe-time register forcing is removed or changed incorrectly, clocks may become unstable. The large table-driven topology also makes index consistency and parent-name accuracy critical. The notifier is another sharp edge: wrong bypass-parent selection could destabilize CPU/RISC-V rate transitions.

## Test/build signals
Build signals include `CONFIG_SUN20I_D1_CCU` selecting this object through Kbuild. Runtime signals are successful probe, correct export of the large onecell clock table and reset map, and stable operation of subsystems that depend on the PLL and fanout fixups performed during probe.
