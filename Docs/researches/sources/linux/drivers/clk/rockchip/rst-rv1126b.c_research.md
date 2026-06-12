# Research: sources/linux/drivers/clk/rockchip/rst-rv1126b.c

## Purpose
This file defines the RV1126B reset mapping used by the generic Rockchip reset backend. It is notable for covering many independent CRU regions: TOP, BUS, PERI, CORE, PMU, PMU1, DDR, SUBDDR, VI, VEPU, NPU, VDO, and VCP.

## Important APIs/data structures
- Region macros such as `TOPCRU_RESET_OFFSET`, `BUSCRU_RESET_OFFSET`, `PERICRU_RESET_OFFSET`, through `VCPCRU_RESET_OFFSET`.
- `static const int rv1126b_register_offset[]`: the multi-domain lookup table keyed by IDs from `rockchip,rv1126b-cru.h`.
- `rv1126b_rst_init()`: one-shot registration helper for the shared reset backend.

## Control flow
- The table encodes both region displacement and register-local bit position so a single reset controller can expose lines from all RV1126B CRU partitions.
- `rv1126b_rst_init()` passes the table, entry count, `reg_base + RV1126B_SOFTRST_CON(0)`, and hiword-write mode to `rockchip_register_softrst_lut()`.
- `softrst.c` later interprets those encoded IDs to compute bank and bit positions during assert/deassert requests.

## Dependencies
- `<dt-bindings/reset/rockchip,rv1126b-cru.h>` for the reset-ID namespace.
- `clk.h` for SoC-specific reset register macros and soft-reset API declarations.
- The generic reset-controller implementation in `softrst.c`.

## Integration points
- Called directly from `rv1126b_clk_init()` in `clk-rv1126b.c`, so clock and reset registration are part of the same CRU bring-up sequence.
- Exposes reset lines to all RV1126B device drivers through the standard Linux reset-controller interface.

## Risks
- The many CRU regions make the encoded-offset scheme harder to audit than single-domain reset files.
- A wrong domain macro shifts every following entry into the wrong address block.
- Because the table is bound tightly to dt-binding reset IDs, header drift or rebasing mistakes can corrupt consumers system-wide.

## Test/build signals
- Build-time signal is clean compilation against the RV1126B reset dt-binding and `clk.h` macro definitions.
- Runtime signal is correct reset behavior across all CRU domains, especially when coupled with the RV1126B clock provider in `clk-rv1126b.c`.
- There are no in-file diagnostics beyond whether the generic reset-controller registration succeeds.
