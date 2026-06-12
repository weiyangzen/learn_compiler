# Research: sources/linux/drivers/clk/rockchip/rst-rk3588.c

## Purpose
This file maps RK3588 reset IDs onto hardware reset bits for the shared Rockchip soft-reset controller. It spans the main CRU, PHPTOP CRU, SECURE CRU, and PMU1 CRU domains, reflecting RK3588’s large and partitioned reset layout.

## Important APIs/data structures
- Region macros: `RK3588_CRU_RESET_OFFSET`, `RK3588_PHPTOPCRU_RESET_OFFSET`, `RK3588_SECURECRU_RESET_OFFSET`, `RK3588_PMU1CRU_RESET_OFFSET`.
- `static const int rk3588_register_offset[]`: the large designated-initializer lookup table indexed by `rockchip,rk3588-cru.h` IDs.
- `rk3588_rst_init()`: bridge from SoC init code into `rockchip_register_softrst_lut()`.

## Control flow
- The file statically enumerates reset positions by `SOFTRST_CONxx` bank comment, including domain shifts for PHPTOP, secure, and PMU1 ranges.
- `rk3588_rst_init()` registers the table against `reg_base + RK3588_SOFTRST_CON(0)` with hiword-mask semantics.
- After registration, the generic reset controller in `softrst.c` performs all actual assert/deassert writes.

## Dependencies
- `<dt-bindings/reset/rockchip,rk3588-cru.h>` for reset IDs.
- `clk.h` for offset macros and the soft-reset registration interface.
- The shared `softrst.c` implementation for runtime behavior.

## Integration points
- Called by the RK3588 clock/reset driver after CRU mapping.
- Integrates secure and non-secure reset banks into one Linux reset-controller view.

## Risks
- This is the largest table in the subset, so review burden is high and off-by-one mistakes are easy.
- A few entries include comments such as “missing in TRM”, which signals documentation ambiguity and a higher chance of hardware/driver divergence.
- Secure-domain mistakes can have system-wide side effects beyond a single peripheral.

## Test/build signals
- Compile-time signal is successful resolution of all RK3588 reset IDs and macros.
- Runtime signal is broad: many subsystems depend on these mappings, so failures often show up as peripheral probe, resume, or recovery issues.
- No local consistency checker verifies table coverage or duplicates.
