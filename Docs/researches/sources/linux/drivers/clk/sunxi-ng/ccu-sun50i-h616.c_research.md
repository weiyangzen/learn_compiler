# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-h616.c

## Purpose
This file implements the main CCU driver for the Allwinner H616 family. It extends the H6-style clock controller model with extra PLLs and export points, then applies H616-specific probe fixups and notifier-based safeguards for both CPU and GPU dynamic rate changes.

## Important APIs/Data Structures
- PLLs are modeled with `struct ccu_mult`, `struct ccu_nkmp`, and `struct ccu_nm`; H616 adds extra DDR and video PLL coverage compared with H6.
- `pll_audio_sdm_table[]` describes exact sigma-delta settings for the high-speed audio PLL.
- `sun50i_h616_ccu_clks[]`, `sun50i_h616_hw_clks`, `sun50i_h616_ccu_resets[]`, and `sun50i_h616_ccu_desc` form the registration/export contract.
- Probe helper arrays `pll_regs[]`, `pll_video_regs[]`, and `usb2_clk_regs[]` centralize repetitive register initialization.
- `sun50i_h616_cpu_nb`, `sun50i_h616_pll_cpu_nb`, `sun50i_h616_gpu_nb`, and `sun50i_h616_pll_gpu_nb` combine mux and PLL notifiers to make CPU/GPU rate changes safer.

## Control Flow
- The file statically defines clocks, then hardware export tables, then reset maps, then the probe/driver scaffolding.
- `sun50i_h616_ccu_probe()` maps MMIO, enables lock and output-enable bits across all PLLs, clears unsupported video PLL output-divider bits, normalizes OHCI 12 MHz mux selections, programs audio PLL divider bits for SDM-friendly operation, constrains `gpu1` input divider to target a safe 400 MHz source, and forces HDMI CEC to the usable parent.
- Probe registers the CCU descriptor through `devm_sunxi_ccu_probe()`.
- After registration, probe installs CPU and GPU mux notifiers plus CPU and GPU PLL re-lock notifiers.
- The platform driver matches `"allwinner,sun50i-h616-ccu"`.

## Dependencies
- Uses Linux clock/provider, IO, module, and platform-device APIs.
- Depends on the same sunxi-ng CCU helper layers as H6, plus `ccu-sun50i-h616.h` for local numbering.
- Shares behavior and design lineage with `ccu-sun50i-h6.c`, but with H616-specific parent sets and probe policy.

## Integration Points
- Provides the primary H616 clock/reset provider for DT consumers.
- Interacts with cpufreq/DVFS and GPU clock consumers through the notifier infrastructure.
- Supplies clocks to multimedia, USB, HDMI, DRAM, audio, and general peripheral drivers that consume H616 CCU IDs.

## Risks
- Probe-time register writes compensate for partially modelled PLL semantics, so correctness depends on those assumptions remaining valid for the supported silicon.
- CPU/GPU dynamic clock safety is distributed across both mux and PLL notifiers; missing or broken notifier behavior could cause instability during rate transitions.
- The GPU and audio setup encode specific “safe” or “recommended” divider policies rather than exposing the raw full hardware behavior.
- As with other large CCU drivers, the array-heavy export/reset tables are vulnerable to subtle indexing mistakes that compile but break specific consumers.

## Test/Build Signals
- Successful MMIO mapping plus `devm_sunxi_ccu_probe()` completion are the primary runtime registration signals.
- The presence of four notifier registrations is a strong signal that dynamic rate-change paths are expected and should be exercised in system testing.
- Build integration is shown by `MODULE_DEVICE_TABLE`, `module_platform_driver`, and the dependency on the shared `SUNXI_CCU` namespace.
- DT compatibility centers on `"allwinner,sun50i-h616-ccu"` and correct alignment of `sun50i_h616_hw_clks` with the header-defined indices.
