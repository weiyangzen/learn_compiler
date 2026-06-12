# Research: sources/linux/drivers/clk/sunxi-ng/ccu_nm.h

## Purpose
This header defines the N/M clock class and macro constructors for plain, fractional, sigma-delta, rate-limited, and closest-rate SUNXI CCU PLLs.

## Important APIs/Data Structures
- `struct ccu_nm` stores enable/lock bits, `n` and `m` metadata, embedded `ccu_frac_internal` and `ccu_sdm_internal`, optional `fixed_post_div`, local min/max rate fields, and `struct ccu_common`.
- Macro families include `SUNXI_CCU_NM_WITH_SDM_GATE_LOCK`, `...WITH_FRAC_GATE_LOCK`, min/max variants, and a closest-rate variant that adds `CCU_FEATURE_CLOSEST_RATE`.
- `hw_to_ccu_nm()` downcasts from `clk_hw`.
- Declares exported `ccu_nm_ops`.

## Control Flow
- No executable logic exists here, but macro choice determines whether `ccu_nm.c` sees fractional or sigma-delta capability and whether it uses closest-rate policy.

## Dependencies
- Linux clock-provider APIs.
- Local `ccu_common.h`, `ccu_div.h`, `ccu_frac.h`, `ccu_mult.h`, and `ccu_sdm.h`.

## Integration Points
- Used throughout SoC-specific CCU PLL declarations.
- Consumed directly by `ccu_nm.c`.

## Risks
- The many macro variants make it easy to select the wrong feature mix for a PLL.
- Local `min_rate`/`max_rate` fields in the struct are separate from `common.min_rate/max_rate`, which can confuse maintenance.

## Test/Build Signals
- Build signal is successful macro expansion and linkage to `ccu_nm_ops`.
- Runtime signal is correct feature-driven behavior in `ccu_nm.c`.
