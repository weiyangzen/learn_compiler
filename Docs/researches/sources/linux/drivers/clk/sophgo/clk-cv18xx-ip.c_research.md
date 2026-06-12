# Research: sources/linux/drivers/clk/sophgo/clk-cv18xx-ip.c

## Purpose
Implements the common clock framework operation callbacks for CV18xx non-PLL clocks: gates, dividers, bypass dividers, muxes, bypass muxes, multi-muxes, and audio clocks.

## Important APIs/Data Structures
- Exports `const struct clk_ops` instances:
  - `cv1800_clk_gate_ops`
  - `cv1800_clk_div_ops`
  - `cv1800_clk_bypass_div_ops`
  - `cv1800_clk_mux_ops`
  - `cv1800_clk_bypass_mux_ops`
  - `cv1800_clk_mmux_ops`
  - `cv1800_clk_audio_ops`
- Uses typed wrappers from `clk-cv18xx-ip.h`: `cv1800_clk_gate`, `cv1800_clk_div`, `cv1800_clk_bypass_div`, `cv1800_clk_mux`, `cv1800_clk_bypass_mux`, `cv1800_clk_mmux`, and `cv1800_clk_audio`.
- Core helpers include `mux_helper_determine_rate()`, `div_helper_set_rate()`, and `div_helper_get_clockdiv()`.

## Control Flow
Each clock class implements standard CCF callbacks around the shared register helpers. Gates are simple enable/disable wrappers. Dividers and muxes use helper routines to determine the best parent/rate combination, optionally honoring `CLK_SET_RATE_NO_REPARENT`. Bypass variants expose an extra virtual parent path controlled by a bypass bit. MMUX clocks add dual divider/mux banks and parent-index translation tables. Audio clocks derive `m/n` synthesizer values from the GCD of parent and target rates, program the fields, and trigger divider update bits.

## Dependencies
- Common register helpers from `clk-cv18xx-common.h`.
- Generic CCF utilities such as `divider_determine_rate()`, `divider_get_val()`, and `clk_hw_get_parent_by_index()`.
- `<linux/gcd.h>` for audio clock ratio simplification.

## Integration Points
- Used by the static clock objects declared in `clk-cv1800.c`.
- Encodes most runtime parent/rate behavior for CV18xx peripheral clocks.
- Depends on the top-level probe path to populate `common.base` and `common.lock`.

## Risks
- The file is dense and highly stateful; mistakes in parent-index translation or bypass semantics can return valid-looking but wrong rates.
- There are visible code-quality warning signs in this snapshot, including duplicated local declarations and duplicated `return` text in helper functions, which increase review risk even if upstream sources differ.
- Some callbacks silently no-op in bypass modes, so consumers may believe a rate change succeeded when hardware remained on the bypass path.

## Test/Build Signals
- Build signal: linked into the aggregated CV1800 clock driver and exports all IP-style `clk_ops`.
- Runtime behavior is validated only indirectly through CCF operations like `clk_set_rate()`, `clk_set_parent()`, and enable queries.
- No dedicated tests or assertions beyond standard kernel helper behavior are present.
