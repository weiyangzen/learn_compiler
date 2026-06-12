# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-a83t.c

## Purpose
This file implements the Allwinner A83T main CCU driver. It models the A83T's dual-cluster CPU PLL topology, lock-register-based PLLs, buses, display and multimedia clocks, reset mappings, and probe-time fixups needed to coerce complex PLL hardware into the simpler modes supported by the driver.

## Important APIs/Data Structures
- Many PLLs are declared directly as `struct ccu_mult`, `struct ccu_nm`, or `struct ccu_nkmp` because the A83T has a dedicated lock register and more unusual multiplier/divider layouts.
- `CCU_SUN8I_A83T_LOCK_REG` and `CCU_FEATURE_LOCK_REG` are central to how PLL lock bits are modeled.
- `sun8i_a83t_ccu_clks[]`, `sun8i_a83t_hw_clks`, `sun8i_a83t_ccu_resets[]`, and `sun8i_a83t_ccu_desc` form the normal registration/export path.
- `sun8i_a83t_cpu_pll_fixup()` encapsulates the probe-time normalization for the two cluster CPU PLLs when the P divider is active.

## Control Flow
- Static initialization defines PLLs for both CPU clusters, audio/video/DDR/peripheral/GPU/HSIC/DE/video1, then bus clocks, gate clocks, module clocks, export tables, and reset maps.
- `sun8i_a83t_ccu_probe()` maps the MMIO resource, enforces audio PLL divider defaults (`d1 = 0`, `d2 = 1`), then calls `sun8i_a83t_cpu_pll_fixup()` on both CPU cluster PLL registers.
- `sun8i_a83t_cpu_pll_fixup()` checks whether the CPU PLL P divider is in use, resets the multiplier to a safe value (`17`), clears the P divider, and writes the corrected register value back.
- After those fixups, the driver delegates registration to `devm_sunxi_ccu_probe()`.

## Dependencies
- Linux platform-driver, MMIO, and clock-provider infrastructure.
- sunxi-ng helper headers including `ccu_common.h`, `ccu_reset.h`, `ccu_div.h`, `ccu_gate.h`, `ccu_mp.h`, `ccu_mux.h`, `ccu_nkmp.h`, `ccu_nm.h`, and `ccu_phase.h`.
- Local index definitions in `ccu-sun8i-a83t.h`.

## Integration Points
- Matches DT compatible `allwinner,sun8i-a83t-ccu`.
- Exports two CPU cluster source clocks (`c0cpux` and `c1cpux`) and the rest of the SoC clock/reset infrastructure to consumers.
- The A83T DE2 and PRCM CCU drivers in the same directory depend on the A83T main CCU exposing expected parents like `pll-de` and shared reset/clock behavior.

## Risks
- The driver intentionally simplifies hardware: CPU PLLs are treated as multiplier-only with P forced to `/1`, and the audio PLL ignores some divider flexibility. That keeps software manageable but narrows the modeled hardware behavior.
- The CPU PLL fixup rewrites live registers during probe. If firmware left unusual but valid settings in place, the driver may silently replace them.
- Because lock bits live in a separate lock register, mistakes in `lock_reg` or lock-bit assignments could affect rate-change synchronization across multiple PLLs.
- Table size and index alignment with `ccu-sun8i-a83t.h` remain a maintenance risk.

## Test/Build Signals
- Build signals include successful use of `CCU_FEATURE_LOCK_REG`, the large onecell export table, and the A83T-specific reset map.
- Runtime signals are successful MMIO mapping, successful audio and CPU PLL fixups, and successful `devm_sunxi_ccu_probe()`.
- Functional validation should include dual-cluster CPU clock operation, expected parentage for display-related clocks, and ordinary consumer acquisition/reset behavior.

