# Research: sources/linux/drivers/clk/sunxi-ng/ccu_nk.h

## Purpose
This header defines the SUNXI CCU N/K clock class metadata and macro constructor for clocks using the `parent * N * K` formula.

## Important APIs/Data Structures
- `struct ccu_nk` carries enable and lock bits, multiplier metadata for `n` and `k`, optional `fixed_post_div`, and `struct ccu_common`.
- `SUNXI_CCU_NK_WITH_GATE_LOCK_POSTDIV(...)` instantiates an N/K clock with gate, lock, and fixed post-divider support.
- `hw_to_ccu_nk()` downcasts from framework `clk_hw`.
- Declares exported `ccu_nk_ops`.

## Control Flow
- No executable flow exists here.
- Macro initialization sets `CCU_FEATURE_FIXED_POSTDIV` when the post-divider variant is used, which changes behavior in `ccu_nk.c`.

## Dependencies
- Linux clock-provider APIs.
- Local `ccu_common.h`, `ccu_div.h`, and `ccu_mult.h`.

## Integration Points
- Included by SoC-specific CCU descriptions that declare NK PLLs.
- Consumed operationally by `ccu_nk.c`.

## Risks
- The struct includes an extra `reg` field outside `common`, but operational code uses `common.reg`; maintainers need to be careful which field is meaningful.

## Test/Build Signals
- Build signal is successful macro expansion in SoC source files.
- Runtime signal is indirect through correct `ccu_nk_ops` behavior on instantiated clocks.
