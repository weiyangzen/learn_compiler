# Research: sources/linux/drivers/clk/rockchip/rst-rk3528.c

## Purpose
This file provides the RK3528 reset lookup table for the generic Rockchip soft-reset controller. It maps RK3528 reset IDs onto CRU `SOFTRST_CONxx` register/bit locations spanning core, bus, peripheral, video, PCIe, USB, and DDR-related blocks.

## Important APIs/data structures
- `RK3528_CRU_RESET_OFFSET(id, reg, bit)`: macro encoding a reset line within the main CRU space.
- `static const int rk3528_register_offset[]`: reset-ID lookup table driven by `rockchip,rk3528-cru.h`.
- `rk3528_rst_init()`: wrapper that registers the table against the generic reset-controller backend.

## Control flow
- Static designated initializers encode the full reset topology by `SOFTRST_CON` bank and bit position.
- `rk3528_rst_init()` calls `rockchip_register_softrst_lut()` with the table, count, `reg_base + RK3528_SOFTRST_CON(0)`, and hiword-mask mode.
- After registration, all runtime assert/deassert operations are serviced by `softrst.c`.

## Dependencies
- `<dt-bindings/reset/rockchip,rk3528-cru.h>` for numeric reset IDs.
- `clk.h` for register-offset macros and the soft-reset registration API.

## Integration points
- This file is consumed by the RK3528 CRU driver, which must call `rk3528_rst_init()` once the CRU register window is available.
- The table is interpreted by the shared reset-controller implementation in `softrst.c`.

## Risks
- The file encodes only one CRU address space, so any hidden subdomain offset requirements would have to be folded into the table carefully.
- Mistakes in late entries such as DDR, USB PHY, or PCIe resets can be difficult to diagnose because consumers only see generic reset failures.
- Table maintenance is tightly coupled to dt-binding stability.

## Test/build signals
- Build signal is clean compilation against the RK3528 reset dt-binding header and `clk.h`.
- Runtime signal is successful reset-controller registration and correct operation of drivers requesting RK3528 resets.
- Coverage is indirect; there is no local validation of table completeness.
