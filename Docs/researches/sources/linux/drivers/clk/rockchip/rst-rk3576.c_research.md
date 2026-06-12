# Research: sources/linux/drivers/clk/rockchip/rst-rk3576.c

## Purpose
This file supplies the RK3576 reset lookup table for the Rockchip generic soft-reset backend. It covers several reset regions: main CRU, PHP CRU, secure non-secure CRU, and PMU1 CRU.

## Important APIs/data structures
- Region macros: `RK3576_CRU_RESET_OFFSET`, `RK3576_PHPCRU_RESET_OFFSET`, `RK3576_SECURENSCRU_RESET_OFFSET`, `RK3576_PMU1CRU_RESET_OFFSET`.
- `static const int rk3576_register_offset[]`: sparse array keyed by `rockchip,rk3576-cru.h` reset IDs.
- `rk3576_rst_init()`: single exported initialization helper for reset registration.

## Control flow
- The table groups entries by `SOFTRST_CONxx` bank comments and uses domain-specific base displacements for non-main reset regions.
- `rk3576_rst_init()` hands the encoded table to `rockchip_register_softrst_lut()` with `reg_base + RK3576_SOFTRST_CON(0)` as the register base and hiword writes enabled.
- Runtime reset operations are delegated to the common implementation in `softrst.c`.

## Dependencies
- `<dt-bindings/reset/rockchip,rk3576-cru.h>` for reset identifiers.
- `clk.h` for CRU base macros, reset registration API, and hiword reset flag.

## Integration points
- Expected to be called by the RK3576 clock-controller init sequence once registers are mapped.
- Its encoded offsets must stay aligned with the generic lookup-table interpretation in `softrst.c`.

## Risks
- Several reset domains are multiplexed into one table, which makes offset arithmetic a maintenance hotspot.
- Secure/non-secure domain resets are especially sensitive because wrong mappings can affect privileged hardware blocks.
- Sparse designated entries can hide missing IDs unless compared carefully against the dt-binding header.

## Test/build signals
- Build success verifies that the file matches the RK3576 dt-binding namespace and `clk.h` macro set.
- Runtime testing depends on clients acquiring and toggling resets from all four covered domains.
- Failures are likely to surface as device probe issues rather than explicit reset-controller diagnostics.
