# Research: sources/linux/drivers/clk/rockchip/rst-rk3506.c

## Purpose
This file defines the RK3506 reset-ID to soft-reset register mapping used by the generic Rockchip reset-controller backend. It translates dt-binding reset IDs into packed register/bit positions for the single RK3506 CRU reset block.

## Important APIs/data structures
- `RK3506_CRU_RESET_OFFSET(id, reg, bit)`: macro encoding one reset line as `reg * 16 + bit`.
- `static const int rk3506_register_offset[]`: sparse lookup table keyed by dt-binding reset IDs from `rockchip,rk3506-cru.h`.
- `rk3506_rst_init()`: integration hook that registers the lookup table with the generic soft-reset controller.

## Control flow
- The file is almost entirely declarative: the reset table assigns IDs to `SOFTRST_CONxx` register positions across CPU, bus, DDR, USB, audio, and VIO domains.
- `rk3506_rst_init()` passes the table, its size, the CRU reset base `reg_base + RK3506_SOFTRST_CON(0)`, and `ROCKCHIP_SOFTRST_HIWORD_MASK` into `rockchip_register_softrst_lut()`.
- Runtime reset assert/deassert behavior is then handled by `softrst.c`, not this file.

## Dependencies
- `<dt-bindings/reset/rockchip,rk3506-cru.h>` for the reset ID namespace.
- `clk.h` for `RK3506_SOFTRST_CON(0)`, `ROCKCHIP_SOFTRST_HIWORD_MASK`, and the soft-reset registration prototype.

## Integration points
- Intended to be called from the RK3506 clock-controller init path after CRU registers are mapped.
- Works only in combination with `sources/linux/drivers/clk/rockchip/softrst.c`, which interprets the lookup table and performs the register writes.

## Risks
- Any mismatch between table indices and dt-binding IDs will reset the wrong hardware block.
- The sparse designated-initializer style is compact but makes omissions easy to miss during review.
- The hiword-write assumption must match RK3506 reset register semantics.

## Test/build signals
- Compile-time signal is that the dt-binding constants and `RK3506_SOFTRST_CON` macro all resolve.
- Runtime signals come from successful reset-controller registration and correct assert/deassert behavior for consumers.
- There are no direct self-tests here; errors usually surface only when a consumer toggles a reset line.
