# Research: sources/linux/drivers/clk/tegra/clk-tegra-audio.c

## Purpose
Initializes Tegra audio-related clocks: PLLA, PLLA_OUT0, sync-source clocks for I2S/SPDIF/VIMCLK, mux+gate pairs for audio and DMIC sync clocks, and “2x” audio clocks built from fixed-factor doublers plus per-channel dividers and gates.

## Important APIs/Data Structures
- `struct tegra_sync_source_initdata`: describes synthetic sync-source clocks registered with `tegra_clk_register_sync_source()`.
- `struct tegra_audio_clk_initdata`: describes a sync clock mux register and its gate clock IDs.
- `struct tegra_audio2x_clk_initdata`: describes a doubler/divider/gate chain for audio2x outputs.
- Static tables:
  - `sync_source_clks[]` for `spdif_in_sync`, `i2s*_sync`, `vimclk_sync`.
  - `audio_clks[]` for audio0-4 and SPDIF mux/gate pairs.
  - `dmic_clks[]` for DMIC sync mux/gate pairs.
  - `audio2x_clks[]` for audio0-4/spdif doubler-derived outputs.
- `tegra_audio_sync_clk_init(...)`: shared helper registering per-entry mux then gate clocks.
- `tegra_audio_clk_init(...)`: main exported init routine.

## Control Flow
- `tegra_audio_clk_init()` validates `audio_info` and `num_plls`; if absent it logs an error and warns.
- It registers each audio PLL described by the caller’s `struct tegra_audio_clk_info` array using `tegra_clk_register_pll()`.
- It creates `pll_a_out0` by first registering divider `pll_a_out0_div` off `pll_a`, then wrapping it with `tegra_clk_register_pll_out()`.
- It creates synthetic sync-source clocks for external audio sync inputs using `tegra_clk_register_sync_source(sync_max_rate)`.
- It calls `tegra_audio_sync_clk_init()` for normal audio sync muxes, then preloads all DMIC sync registers with selector `1` to guarantee a valid parent before registering the DMIC mux/gate clocks.
- For each `audio2x_clks[]` entry it builds a chain:
  - fixed-factor doubler `<name>_doubler`
  - 1-bit divider `<name>_div` in `AUDIO_SYNC_DOUBLER`
  - peripheral gate `<name>_2x`

## Dependencies
- Linux CCF registration helpers for muxes, gates, fixed-factor clocks, and DT clock lookups.
- Tegra helpers from `clk.h`/`clk-id.h`, including `tegra_lookup_dt_id()`, `tegra_clk_register_pll()`, `tegra_clk_register_divider()`, `tegra_clk_register_pll_out()`, `tegra_clk_register_sync_source()`, and `tegra_clk_register_periph_gate()`.
- `periph_clk_enb_refcnt` and `clk_doubler_lock` for gate/divider synchronization.

## Integration Points
- Invoked by SoC clock init files (`clk-tegra114.c`, `clk-tegra124.c`) with SoC-specific PLLA parameters and sync max rate.
- Populates the DT clock lookup array supplied via `struct tegra_clk *tegra_clks`.
- Assumes parent clocks such as `pll_a`, `pll_p`, `clk_m`, and sync-source names already exist or are being created in the same init sequence.

## Risks
- The file silently skips clocks whose DT IDs are absent in `tegra_clks`, so misconfigured tables can drop expected clock registrations without hard failure.
- DMIC validity depends on the hard-coded write of selector `1` before registration; if register layout changes, DMIC clocks may come up with invalid parents.
- The 2x divider uses a single shared hardware register and lock; incorrect offset metadata in `audio2x_clks[]` would alias channels.
- Error handling after individual `clk_register_*` calls is minimal; failed registrations propagate as stored pointers without local cleanup.

## Test/Build Signals
- Runtime diagnostic: `pr_err("No audio data passed...")` plus `WARN_ON(1)` if the caller does not provide PLL metadata.
- Successful boot-time creation of named audio clocks and correct parentage for I2S/SPDIF/DMIC paths are the main integration signals.
- Build-time signal is successful compilation against Tegra audio clock ID tables and helper APIs.
