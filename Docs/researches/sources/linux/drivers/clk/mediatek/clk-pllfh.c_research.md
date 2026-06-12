# Research: sources/linux/drivers/clk/mediatek/clk-pllfh.c

## Purpose
This file extends MediaTek PLL support with FHCTL frequency hopping. It selects between a normal PLL registration path and an FHCTL-enhanced path based on DT-discovered support and per-PLL FH metadata.

## Important APIs/data structures
- `struct mtk_fh` wraps `struct mtk_clk_pll` with FHCTL register pointers, FH metadata, an operation table, and a shared spinlock.
- `fhctl_parse_dt()` reads a compatible FHCTL node, extracts participating PLL IDs and SSC percentages, and records the mapped FHCTL base into `struct mtk_pllfh_data`.
- `mtk_fhctl_set_rate()` replaces the normal set-rate path by computing PCW/post-divider values and calling `fh->ops->hopping()`.
- `mtk_clk_register_pllfhs()` and `mtk_clk_unregister_pllfhs()` bulk-register the mixed FHCTL/plain-PLL set.

## Control flow
- DT parsing is separate from registration: the helper finds the FHCTL node, maps it, scans the `clocks` and `mediatek,hopping-ssc-percent` properties, and marks matching `mtk_pllfh_data` entries as enabled.
- During registration, each PLL ID is looked up in the FH table. If FHCTL support is present and enabled, the file allocates `struct mtk_fh`, initializes FHCTL register offsets via `pllfh_init()`, registers the clock with `mtk_pllfh_ops`, and runs `fhctl_hw_init()`.
- PLLs without enabled FH metadata fall back to `mtk_clk_register_pll()`.
- Failure unwinds each previously registered clock using the same FH/plain decision and finally unmaps the MMIO window.

## Dependencies
- MediaTek PLL core from `clk-pll.h` plus FHCTL backend services declared in `clk-fhctl.h`.
- OF helpers, MMIO mapping, device support, delays, and clock registration helpers.

## Integration points
- Designed for MediaTek SoCs whose PLLs may optionally support spread-spectrum control or dynamic voltage/frequency hopping through a separate FHCTL block.
- Reuses the generic PLL registration APIs instead of duplicating power and rate math.

## Risks
- FHCTL enablement is entirely DT-driven; missing or partially populated FHCTL nodes silently downgrade clocks to plain PLLs.
- The code shares one global `pllfh_lock`, which simplifies ordering but couples all FHCTL-backed PLL operations.
- Registration owns two mapped regions conceptually: the regular PLL base and the FHCTL base stored in per-PLL state, which makes teardown slightly fragile.

## Test/build signals
- Exports registration and DT-parsing symbols for other MediaTek clock drivers.
- No local tests exist; expected validation is successful probe plus functioning FHCTL-assisted rate changes on supported hardware.
- The lack of fallback warnings for all unsupported PLLs means runtime hardware behavior is the main correctness signal.
