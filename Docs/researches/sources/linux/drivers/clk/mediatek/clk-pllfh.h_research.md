# Research: sources/linux/drivers/clk/mediatek/clk-pllfh.h

## Purpose
This header defines the data model for MediaTek FHCTL-backed PLLs: runtime state, per-PLL FH register metadata, resolved register pointers, and the abstract FH operations used by `clk-pllfh.c`.

## Important APIs/data structures
- `struct fh_pll_state` carries mutable runtime state such as the FHCTL base, enable flag, and SSC rate.
- `struct fh_pll_data` is the static per-PLL FH descriptor, including FHCTL version, offsets, masks, slopes, and control-bit encodings.
- `struct mtk_pllfh_data` combines runtime state with a constant `fh_pll_data` descriptor.
- `struct fh_pll_regs` stores resolved register addresses after `pllfh_init()`.
- `struct mtk_fh` embeds `struct mtk_clk_pll` and binds it to FHCTL register state and an `fh_operation` table.

## Control flow
- The header itself is declarative. Its structures are filled by `fhctl_parse_dt()` and `pllfh_init()`, then consumed during FHCTL-assisted rate changes and teardown.
- `fh_operation` abstracts the runtime control path, especially `hopping()` for set-rate and `ssc_enable()` for spread-spectrum support.

## Dependencies
- Directly depends on the generic MediaTek PLL header `clk-pll.h`.

## Integration points
- Used by `clk-pllfh.c` and the FHCTL backend implementation reached through `clk-fhctl.h`.
- SoC support code provides `struct mtk_pllfh_data` arrays aligned with the normal `struct mtk_pll_data` PLL tables.

## Risks
- The split between static descriptor fields and mutable runtime state requires the arrays to stay aligned by PLL ID.
- FHCTL versioning is handled externally through offset tables; mismatched `fh_ver` values can produce wrong register addressing.
- Runtime `state.base` is populated from DT parsing rather than the normal PLL registration flow, so missing parsing leaves otherwise valid descriptors inactive.

## Test/build signals
- Header-only interface with public registration and DT parsing prototypes.
- Build-time coverage comes from FHCTL-capable MediaTek clock drivers that include it.
- No direct tests are defined; runtime behavior on hardware is the main signal.
