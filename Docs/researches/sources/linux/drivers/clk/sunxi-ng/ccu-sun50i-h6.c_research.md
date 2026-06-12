# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-h6.c

## Purpose
This file implements the main H6 CCU driver. It models H6 PLLs, CPU/bus roots, multimedia and peripheral clocks, reset lines, and the probe-time register fixups required before the generic sunxi CCU framework can safely expose the clock tree.

## Important APIs/Data Structures
- PLLs are modeled with `struct ccu_mult`, `struct ccu_nkmp`, and `struct ccu_nm`, reflecting the H6 register formulas and forced divider constraints.
- `pll_audio_sdm_table[]` captures the sigma-delta settings needed for exact audio-family rates.
- `sun50i_h6_ccu_clks[]`, `sun50i_h6_hw_clks`, and `sun50i_h6_ccu_resets[]` are the central registration/export tables.
- `sun50i_h6_ccu_desc` is the descriptor passed into `devm_sunxi_ccu_probe()`.
- `sun50i_h6_cpu_nb` is a `struct ccu_mux_nb` used to reparent CPU during CPU PLL rate changes.
- Probe helper arrays `pll_regs[]`, `pll_video_regs[]`, and `usb2_clk_regs[]` drive bulk register fixups.

## Control Flow
- Static initialization defines the H6 clock graph, then exported clock/reset tables, then the platform-driver probe path.
- `sun50i_h6_ccu_probe()` maps the CCU register block.
- Probe forces GPU PLL and GPU clock divider fields to safe defaults, enables lock bits on all PLLs, clears unsupported video PLL output-divider bits, forces OHCI 12 MHz clock muxes to a known-valid source, programs audio PLL post/output dividers for exact audio rates, and switches HDMI CEC away from an unusable parent.
- Probe registers the descriptor through `devm_sunxi_ccu_probe()`.
- After registration, the driver installs a CPU mux notifier so CPU PLL rate changes temporarily bypass through a safe parent.
- `module_platform_driver()` binds to `"allwinner,sun50i-h6-ccu"`.

## Dependencies
- Uses Linux clock/provider, IO, module, and platform-device APIs.
- Depends on the sunxi-ng CCU core plus helper layers from `ccu_div.h`, `ccu_gate.h`, `ccu_mp.h`, `ccu_mult.h`, `ccu_nk.h`, `ccu_nkm.h`, `ccu_nkmp.h`, and `ccu_nm.h`.
- Includes `ccu-sun50i-h6.h` for local exported clock numbering.

## Integration Points
- Provides the main H6 clock/reset provider referenced by device tree consumers.
- Feeds CPU/DVFS flows through the CPU PLL and CPU mux notifier integration.
- Supplies clock parents for many multimedia blocks, including HDMI, display, audio, USB, and DRAM-adjacent clocks.
- Shares the common sunxi CCU namespace through `MODULE_IMPORT_NS("SUNXI_CCU")`.

## Risks
- Several probe-time fixups override undocumented or partially modelled hardware bits; these are necessary but brittle if reused across revisions without validation.
- Audio and video PLL handling intentionally constrains some hardware flexibility, which can surprise future feature work if someone expects the raw register model.
- The forced GPU default and CEC parent assumptions are board/silicon safety measures; if they stop matching hardware reality, failures may appear only at runtime.
- The file is large and table-heavy, so subtle ID, parent-order, or reset-bit mistakes can compile cleanly and break specific peripherals later.

## Test/Build Signals
- Primary runtime success signal is successful `devm_sunxi_ccu_probe()` after all register sanitization steps.
- Correct DT integration depends on the `"allwinner,sun50i-h6-ccu"` compatible and the `sun50i_h6_hw_clks` ID map.
- The presence of notifier registration indicates expected interaction with cpufreq or other dynamic clock users, which should be exercised to validate rate-change safety.
- Build integration is visible through `MODULE_DEVICE_TABLE`, `module_platform_driver`, and successful linkage against the shared sunxi CCU helper APIs.
