# Research: sources/linux/drivers/clk/sunxi-ng/ccu_nkmp.h

## Purpose
This header defines the N/K/M/P clock metadata and macro constructor for SUNXI CCU clocks using the `parent * N * K >> P / M` style formula.

## Important APIs/Data Structures
- `struct ccu_nkmp` stores enable/lock bits, factor metadata for `n`, `k`, `m`, and `p`, plus optional `fixed_post_div`, `max_rate`, and `struct ccu_common`.
- `SUNXI_CCU_NKMP_WITH_GATE_LOCK(...)` constructs a fixed-parent NKMP clock.
- `hw_to_ccu_nkmp()` downcasts from `clk_hw`.
- Declares exported `ccu_nkmp_ops`.

## Control Flow
- No runtime flow here.
- Macro initialization determines which fields are active and which `clk_ops` are attached.

## Dependencies
- Linux clock-provider APIs.
- Local `ccu_common.h`, `ccu_div.h`, and `ccu_mult.h`.

## Integration Points
- Used by SoC-specific CCU descriptions for complex PLLs.
- Consumed by `ccu_nkmp.c`.

## Risks
- `max_rate` is present in the struct but not populated by the basic macro, so manual overrides are required where rate clamping matters.

## Test/Build Signals
- Build signal is successful macro expansion and linkage.
- Runtime signal is indirect through correct `ccu_nkmp_ops` behavior.
