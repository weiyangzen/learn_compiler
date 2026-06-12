# Research: sources/linux/drivers/clk/sunxi-ng/ccu_nkm.h

## Purpose
This header defines the N/K/M clock class metadata and macro constructors for SUNXI CCU clocks using the formula `parent * N * K / M`.

## Important APIs/Data Structures
- `struct ccu_nkm` stores enable/lock bits, `n`, `k`, and `m` factor metadata, optional mux metadata, optional `fixed_post_div`, and two constraint fields: `max_m_n_ratio` and `min_parent_m_ratio`.
- Macros `SUNXI_CCU_NKM_WITH_MUX_GATE_LOCK` and `SUNXI_CCU_NKM_WITH_GATE_LOCK` build muxed or fixed-parent instances.
- `hw_to_ccu_nkm()` downcasts framework state.
- Declares exported `ccu_nkm_ops`.

## Control Flow
- No runtime flow is implemented here.
- Macro selection decides whether mux helper participation is available to `ccu_nkm.c`.

## Dependencies
- Linux clock-provider APIs.
- Local `ccu_common.h`, `ccu_div.h`, and `ccu_mult.h`.

## Integration Points
- Consumed by SoC-specific CCU files for N/K/M PLL/module clocks.
- Operational semantics are implemented in `ccu_nkm.c`.

## Risks
- Constraint fields are part of the struct but not set by the basic macros, so custom initializers must fill them manually if needed.

## Test/Build Signals
- Build signal is successful macro use and linkage to `ccu_nkm_ops`.
- Runtime signal is correct factor and parent behavior on instantiated clocks.
