# Research: sources/linux/drivers/clk/rockchip/rst-rk3562.c

## Purpose
This file defines the RK3562 reset mapping for a multi-domain clock/reset layout. Unlike simpler single-CRU files, it encodes reset IDs across main CRU, PMU0, PMU1, DDR, SUBDDR, and PERI reset regions into one lookup table consumed by the shared Rockchip reset backend.

## Important APIs/data structures
- Domain-specific macros: `RK3562_CRU_RESET_OFFSET`, `RK3562_PMU0CRU_RESET_OFFSET`, `RK3562_PMU1CRU_RESET_OFFSET`, `RK3562_DDRCRU_RESET_OFFSET`, `RK3562_SUBDDRCRU_RESET_OFFSET`, `RK3562_PERICRU_RESET_OFFSET`.
- `static const int rk3562_register_offset[]`: designated-initializer table mapping dt-binding reset IDs to encoded offsets.
- `rk3562_rst_init()`: registration hook into `rockchip_register_softrst_lut()`.

## Control flow
- Each table entry stores both a domain displacement and a register-local bit position, letting one reset controller cover several discontiguous reset banks.
- `rk3562_rst_init()` registers the lookup table against `reg_base + RK3562_SOFTRST_CON(0)` with hiword-mask semantics enabled.
- The generic reset controller later decodes those values in `softrst.c` by dividing/modding against the per-register width.

## Dependencies
- `<dt-bindings/reset/rockchip,rk3562-cru.h>` for ID definitions.
- `clk.h` for the SoC reset macros and the generic registration API.
- `softrst.c` for runtime implementation.

## Integration points
- Called by the RK3562 clock/reset driver after the CRU register base is mapped.
- Integrates multiple reset subdomains behind one Linux `reset_controller_dev`.

## Risks
- Multi-domain offset encoding is more error-prone than single-domain tables because the effective ID value also carries a base displacement.
- If the encoded offsets do not line up with the generic `num_per_reg` calculation in `softrst.c`, reset targeting breaks silently.
- The file depends on dt-binding IDs remaining stable across all domains.

## Test/build signals
- Compile-time confirmation comes from successful use of all RK3562-specific dt-binding IDs and CRU offset macros.
- Runtime confirmation is correct reset behavior across main and auxiliary domains such as PMU and DDR.
- There is no built-in sanity check that every domain region is complete or non-overlapping.
