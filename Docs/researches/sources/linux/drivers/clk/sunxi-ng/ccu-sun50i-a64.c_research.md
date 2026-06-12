# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-a64.c

## Purpose
This file implements the main CCU driver for the Allwinner A64 SoC. It describes the A64 clock tree, exposes clock/reset IDs through `clk_hw_onecell_data` and `ccu_reset_map`, and registers the MMIO-backed CCU with the generic sunxi-ng framework via a platform driver.

## Important APIs/Data Structures
- `struct ccu_nkmp`, `struct ccu_nk`, `struct ccu_nm`, `struct ccu_nkm`, `struct ccu_div`, `struct ccu_mux`, `struct ccu_mp`, and gate macros model PLLs, bus clocks, module clocks, and muxes.
- `sun50i_a64_ccu_clks[]` is the master array of `struct ccu_common *` entries that the framework iterates over when registering clocks.
- `sun50i_a64_hw_clks` maps exported clock IDs from the dt-bindings to `struct clk_hw *`.
- `sun50i_a64_ccu_resets[]` provides reset register/bit mappings for consumers.
- `sun50i_a64_ccu_desc` packages clocks, hw clock map, and resets for `devm_sunxi_ccu_probe`.
- `struct ccu_pll_nb sun50i_a64_pll_cpu_nb` and `struct ccu_mux_nb sun50i_a64_cpu_nb` install notifier-based safety around CPU PLL rate changes.

## Control Flow
- File scope statically defines PLLs first, then bus roots, then peripheral/module gates and muxes, followed by exported clock tables and reset tables.
- `sun50i_a64_ccu_probe()` maps the register block with `devm_platform_ioremap_resource()`.
- Probe forces the audio PLL 1x divider to 1 and writes a hard-coded `0x515` configuration into the MIPI PLL register so unsupported modes are avoided.
- Probe calls `devm_sunxi_ccu_probe()` to register all clocks/resets with the common sunxi CCU framework.
- After registration, probe installs a PLL notifier to gate/ungate CPU PLL transitions and a mux notifier to temporarily reparent CPU during CPU PLL rate changes.
- `module_platform_driver()` binds the driver to `"allwinner,sun50i-a64-ccu"`.

## Dependencies
- Relies on Linux clock/provider, IO, module, and platform-device infrastructure.
- Depends heavily on sunxi-ng helper headers such as `ccu_common.h`, `ccu_reset.h`, `ccu_div.h`, `ccu_gate.h`, `ccu_mp.h`, `ccu_mult.h`, `ccu_nk.h`, `ccu_nkm.h`, `ccu_nkmp.h`, `ccu_nm.h`, and `ccu_phase.h`.
- Includes `ccu-sun50i-a64.h` for internal clock numbering aligned with dt-bindings.

## Integration Points
- Supplies clocks and resets to DT consumers that reference the A64 CCU compatible string.
- Exports CPU, PLL, bus, DRAM, USB, display, and audio-related clocks consumed by other A64 drivers.
- Integrates with the generic sunxi CCU framework via `devm_sunxi_ccu_probe()`.
- CPU frequency and DVFS flows depend on the notifier-backed CPU PLL and CPU mux handling implemented here.

## Risks
- Probe writes fixed magic values for MIPI PLL setup; if documentation or silicon variants differ, this is fragile.
- Audio PLL behavior is intentionally constrained to exact supported divider settings, so users expecting a fully general variable divider could see surprising rate behavior.
- CPU clock safety depends on notifiers being registered and matching actual hardware timing assumptions; errors here can destabilize the system during rate changes.
- The file is large and table-driven, so mismatched clock IDs or array entries can silently miswire consumers.

## Test/Build Signals
- Build-time signals include the compile-time coupling to `dt-bindings/clock/sun50i-a64-ccu.h` and `dt-bindings/reset/sun50i-a64-ccu.h` through the paired header.
- Registration success is signaled by `devm_sunxi_ccu_probe()` returning 0 and the platform driver binding to `"allwinner,sun50i-a64-ccu"`.
- Runtime sanity depends on successful MMIO mapping, clock registration, and correct CPU notifier operation during rate changes.
- The `MODULE_DEVICE_TABLE`, `module_platform_driver`, and `MODULE_IMPORT_NS("SUNXI_CCU")` macros show this is built as a normal platform CCU module within the shared sunxi CCU namespace.
