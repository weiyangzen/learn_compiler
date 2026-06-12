# Research: sources/linux/drivers/clk/tenstorrent/atlantis-prcm.c

## Purpose
This file implements the Tenstorrent Atlantis PRCM clock controller for the RCPU domain. It models PLLs, muxes, dividers, simple gates, shared-reference-counted gates, and fixed-factor clocks on top of the common clock framework and publishes them from an MMIO-backed regmap.

## Important APIs/Data Structures
- Core wrapper types:
  - `struct atlantis_clk_common` stores `clkid`, `regmap`, and `clk_hw`.
  - Specialized wrappers `atlantis_clk_mux`, `atlantis_clk_gate`, `atlantis_clk_divider`, `atlantis_clk_pll`, `atlantis_clk_gate_shared`, and `atlantis_clk_fixed_factor`.
- Key clock ops:
  - `atlantis_clk_mux_ops`
  - `atlantis_clk_gate_ops`
  - `atlantis_clk_divider_ops`
  - `atlantis_clk_pll_ops`
  - `atlantis_clk_gate_shared_ops`
  - `atlantis_clk_fixed_factor_ops`
- Macro families such as `ATLANTIS_PLL_DEFINE`, `ATLANTIS_MUX_DEFINE`, and `ATLANTIS_GATE_SHARED_DEFINE` create a large static clock topology for Atlantis RCPU/LSIO clocks.
- `struct atlantis_prcm_data` groups the onecell clock array and auxiliary reset device name for a compatible.

## Control Flow
Boot/probe flow is:
1. `atlantis_prcm_probe()` maps registers, creates a regmap, fetches compatible-specific `atlantis_prcm_data`, and calls `atlantis_prcm_clocks_register()`.
2. `atlantis_prcm_clocks_register()` assigns the shared regmap into each static clock object, registers every `clk_hw`, fills a `clk_hw_onecell_data`, and installs an OF provider.
3. Probe then creates a reset auxiliary device via `devm_auxiliary_device_create()` using the compatible’s `reset_name`.

Runtime clock behavior is per clock type:
- Muxes read/write bitfields in a register and use `clk_mux_determine_rate_flags()`.
- Dividers are read-only in this implementation and compute `parent_rate / (val + 1)`.
- PLL enable sequences force bypass, cycle the enable bit, poll for lock, then leave bypass and optionally enable an output gate bit.
- Shared gates serialize access with `refcount_lock` and only touch hardware on first enable / last disable.

## Dependencies
- Common clock framework and parent-data helpers.
- `regmap` MMIO backend and `regmap_read_poll_timeout`.
- DT clock IDs from `dt-bindings/clock/tenstorrent,atlantis-prcm-rcpu.h`.
- Auxiliary bus for reset-device creation.

## Integration Points
- Publishes a onecell clock provider for `compatible = "tenstorrent,atlantis-prcm-rcpu"`.
- Spawns an auxiliary reset device, so this driver is tightly coupled to a separate reset implementation through `reset_name = "rcpu-reset"`.
- The static arrays `atlantis_rcpu_clks[]` and `atlantis_prcm_rcpu_data` are the authoritative map from DT clock IDs to Linux `clk_hw` instances.

## Risks
- `atlantis_clk_pll_enable()` uses a fixed timeout and assumes the lock bit semantics are stable across the domain; variants with different lock timing would fail at runtime.
- `atlantis_prcm_clocks_register()` populates `clk_data->hws[common->clkid]` from static `clkid` values; a bad ID can corrupt the onecell array mapping.
- Shared-gate correctness depends on the software refcount matching hardware sharing. A missing shared user or mismatched gate bit will either over-disable or leak clocks.
- The driver is heavily macro-generated and domain specific; adding more Atlantis domains will likely duplicate static patterns unless refactored.

## Test/Build Signals
- Build signal comes from `CONFIG_TENSTORRENT_ATLANTIS_PRCM` and successful registration of `atlantis-prcm.o`.
- `COMPILE_TEST` coverage is useful because much of the driver is static topology definition.
- Runtime health signals are successful OF provider registration, correct PLL lock polling, and working auxiliary reset-device creation.
