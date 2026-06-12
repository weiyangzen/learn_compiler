# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-r40.c

## Purpose
This file implements the main CCU driver for the Allwinner R40 SoC. It defines a large SoC-wide clock tree, reset map, and several R40-specific behaviors including SATA-related PLL outputs, GMAC register exposure through a constrained regmap, system 32 kHz parent forcing, and CPU PLL notifier setup.

## Important APIs/Data Structures
- Clock objects cover a broad range of primitive types: `struct ccu_nkmp pll_cpu_clk`, `struct ccu_nk pll_periph0_clk`, `struct ccu_div pll_periph0_sata_clk`, `struct ccu_nkm pll_sata_clk`, and many `SUNXI_CCU_*` macro-defined gates, muxes, and module clocks.
- Multiple comments encode hardware validity constraints that the code cannot fully enforce, especially around PLL `N*K` or `N/M` ranges and MIPI requirements.
- `sun8i_r40_hw_clks`, `sun8i_r40_ccu_resets[]`, and `sun8i_r40_ccu_desc` form the normal export and reset-provider path.
- `sun8i_r40_pll_cpu_nb` and `sun8i_r40_cpu_nb` implement safe CPU rate-change sequencing.
- `sun8i_r40_ccu_regmap_config` plus `sun8i_r40_ccu_regmap_accessible_reg()` expose only the GMAC config register at `0x164` to outside users.

## Control Flow
- Static initialization defines the full clock tree, onecell export table, reset map, CCU descriptor, notifier objects, and constrained regmap configuration.
- `sun8i_r40_ccu_probe()` maps the MMIO block, then performs four probe-time hardware normalizations before registration.
- Probe forces the audio PLL 1x divider to `1`, forces the MIPI PLL into MIPI mode, forces OHCI 12 MHz parenting through the 48 MHz-derived path, and forces the system 32 kHz parent to LOSC output from the RTC module using a keyed register write.
- Probe creates a restricted MMIO regmap for the GMAC configuration register, then calls `devm_sunxi_ccu_probe()`.
- After successful registration, it registers CPU PLL and CPU mux notifiers to protect CPU rate changes.

## Dependencies
- Linux clock-provider, platform-driver, MMIO, module, and regmap infrastructure.
- sunxi-ng CCU helpers for common clocks, resets, muxes, PLLs, and phase handling.
- Local index definitions in `ccu-sun8i-r40.h`.

## Integration Points
- Matches DT compatible `allwinner,sun8i-r40-ccu`.
- Supplies clocks and resets to a wide range of R40 consumers including SATA, GMAC, TV/display, USB, audio, GPU, DRAM, and buses.
- Exposes a restricted regmap to the dwmac-sun8i GMAC driver so that driver can access only its configuration register without overriding core CCU state.
- Depends on an RTC-provided LOSC output by force-selecting it as the system 32 kHz source during probe.

## Risks
- This file contains several explicit TODO comments about hardware validity ranges that the driver does not enforce. Consumers may request rates that are mathematically accepted by the framework but outside hardware recommendations.
- The probe routine writes several policy decisions directly into hardware, including system 32 kHz parent selection; boards or firmware with different expectations could be affected.
- The constrained regmap is a deliberate safety mechanism. Broadening its accessible range casually would increase the risk of non-CCU drivers corrupting central clock state.
- SATA and periph clock relationships are more complex than in simpler SoCs, so parent/derived clock assumptions must stay synchronized with the actual formulas documented in comments.

## Test/Build Signals
- Build signals include successful compilation of the large export table, reset map, regmap config, and notifier objects.
- Runtime signals include successful MMIO mapping, successful probe-time fixups, successful regmap creation, successful `devm_sunxi_ccu_probe()`, and notifier registration.
- Functional validation should cover GMAC integration through the restricted regmap, SATA clock consumers, and CPU rate transitions in addition to standard consumer clock acquisition.

