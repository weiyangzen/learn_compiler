# Research: sources/linux/drivers/clk/meson/clk-dualdiv.c

## Purpose
Implements a Meson-specific dual-divider clock type used for accurate low-frequency generation, especially 32.768 KHz-style clocks in AO/RTC paths. The hardware can operate as a simple divider or alternate between two divider/count pairs to approximate a target rate more precisely.

## Important APIs/Data Structures
- `struct meson_clk_dualdiv_data`: register field descriptions plus a lookup table of supported divider/count combinations.
- `struct meson_clk_dualdiv_param`: one candidate hardware setting with `n1`, `n2`, `m1`, `m2`, and the `dual` mode bit.
- `__dualdiv_param_to_rate()`: core formula translating a setting into an output rate.
- `__dualdiv_get_setting()`: searches the caller-provided table for an exact or closest rate match.
- `meson_clk_dualdiv_ops` and `meson_clk_dualdiv_ro_ops`: read-write and read-only `clk_ops` variants.

## Control Flow
1. `clk_regmap_init` attaches the backing regmap.
2. `recalc_rate` reads the five hardware fields, normalizes them to one-based counters, and computes the resulting rate.
3. `determine_rate` scans the static parameter table and rewrites `req->rate` to the exact or nearest realizable value.
4. `set_rate` rescans the same table and programs the selected tuple into the register fields.
5. Read-only users skip `determine_rate` and `set_rate`, exposing the current hardware state only.

## Dependencies
- Common clock framework divider/rate-request interfaces.
- Meson regmap wrapper from `clk-regmap.h`.
- Parameter descriptions from `clk-dualdiv.h` and the shared `parm.h` helpers.

## Integration Points
- Used by SoC controller files for AO CEC / RTC 32 KHz generation and similar precise low-rate paths.
- Exported in the `CLK_MESON` namespace so topology files can choose either mutable or read-only variants.
- Depends on caller-supplied tables, which lets each SoC describe only validated hardware settings rather than exposing arbitrary divider combinations.

## Risks
- Supported rates are table-limited; if the table is incomplete, `determine_rate` can only approximate or reject requests.
- The rate-selection algorithm uses nearest-match logic after exact-match failure, so consumers must tolerate rounded results.
- One-based hardware counters are stored as zero-based register values; mistakes in that normalization would yield subtle off-by-one frequency bugs.

## Test/Build Signals
- Build signals are successful export of both ops tables and compilation against regmap/parm helpers.
- Runtime validation appears in RTC/CEC style consumers where exact low-rate generation matters.
- Regressions show up as 32 KHz drift, incorrect suspend/CEC timing, or inability to set requested low-power clock rates.
