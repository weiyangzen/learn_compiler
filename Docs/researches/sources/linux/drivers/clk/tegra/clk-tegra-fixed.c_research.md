# Research: sources/linux/drivers/clk/tegra/clk-tegra-fixed.c

## Purpose
Registers fixed-rate and fixed-factor root clocks derived from the oscillator block and preserves/restores oscillator control bits across resume. This file provides the foundational `osc`, `clk_m`, `pll_ref`, and `clk_32k` clocks for later Tegra CAR initialization.

## Important APIs/Data Structures
- `osc_ctrl_ctx`: saved subset of `OSC_CTRL` used during resume.
- `tegra_osc_clk_init(...)`: main initializer that reads oscillator configuration and registers `osc`, `osc_div2`, `osc_div4`, `clk_m`, and `pll_ref`.
- `tegra_fixed_clk_init(...)`: registers the always-fixed `clk_32k`.
- `tegra_clk_osc_resume(...)`: rewrites saved `OSC_CTRL` bits after suspend.

## Control Flow
- `tegra_osc_clk_init()` reads `OSC_CTRL`, caches masked bits into `osc_ctrl_ctx`, extracts oscillator frequency index, and maps it through the caller-provided `input_freqs[]`.
- If the index is invalid or resolves to zero, the function warns and fails with `-EINVAL`.
- It conditionally registers clocks only when the corresponding DT clock IDs exist in the supplied `struct tegra_clk` table:
  - `osc` fixed rate
  - `osc_div2` fixed factor 1/2
  - `osc_div4` fixed factor 1/4
  - `clk_m` fixed factor from `osc`
  - `pll_ref` fixed factor from `osc`, using `OSC_CTRL_PLL_REF_DIV_SHIFT`
- It optionally returns `osc_freq` and `pll_ref_freq` to the caller.
- `tegra_fixed_clk_init()` independently registers `clk_32k` at 32768 Hz.
- `tegra_clk_osc_resume()` merges the saved context bits back into the live `OSC_CTRL` register and fences with `fence_udelay(2, clk_base)`.

## Dependencies
- Linux CCF fixed-rate and fixed-factor clock registration.
- Tegra helper `tegra_lookup_dt_id()` and shared clock ID definitions.
- Raw CAR MMIO access to the oscillator control register.

## Integration Points
- Called very early by SoC clock init files such as `clk-tegra114.c` and `clk-tegra124.c` to establish root clocks and return `osc_freq`/`pll_ref_freq` for PLL registration.
- Resume helper is expected to participate in platform power-management flows that restore CAR oscillator programming.

## Risks
- The oscillator frequency index is trusted to map into the supplied `input_freqs[]`; mismatched SoC tables lead to a hard init failure.
- The file only preserves bits covered by `OSC_CTRL_MASK`; if later hardware revisions need additional state preservation, resume may be incomplete.
- Conditional registration via DT clock lookup can leave expected roots absent if the SoC clock description table is inconsistent.

## Test/Build Signals
- Explicit runtime warning on invalid oscillator configuration.
- Successful downstream PLL registration in SoC init code indirectly validates `pll_ref` and `clk_m` creation.
- Resume correctness is signaled by clocks continuing to operate after suspend without oscillator source drift.
