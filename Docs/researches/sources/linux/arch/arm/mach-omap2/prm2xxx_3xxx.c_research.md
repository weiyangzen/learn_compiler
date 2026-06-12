# Research: sources/linux/arch/arm/mach-omap2/prm2xxx_3xxx.c

## Purpose
This file implements shared OMAP2/OMAP3 PRM primitives: hard-reset assert/deassert/status helpers, memory/logic retention programming, powerdomain transition waiting, and clockdomain wake-dependency management.

## Important APIs/data structures
- Hard-reset APIs: `omap2_prm_is_hardreset_asserted()`, `omap2_prm_assert_hardreset()`, and `omap2_prm_deassert_hardreset()`.
- Powerdomain helpers: `omap2_pwrdm_set_mem_onst()`, `omap2_pwrdm_set_mem_retst()`, `omap2_pwrdm_read_mem_pwrst()`, `omap2_pwrdm_read_mem_retst()`, `omap2_pwrdm_set_logic_retst()`, and `omap2_pwrdm_wait_transition()`.
- Clockdomain wake-dependency helpers: `omap2_clkdm_add_wkdep()`, `del_wkdep()`, `read_wkdep()`, and `clear_all_wkdeps()`.

## Control flow
SoC-specific backends in `prm2xxx.c` and `prm3xxx.c` reuse these helpers directly in their `struct prm_ll_data` and `struct pwrdm_ops` tables. Hard-reset deassertion follows a strict sequence: verify asserted, clear reset status, clear reset control, then poll status until completion or timeout.

## Dependencies
- Includes `powerdomain.h`, `prm2xxx_3xxx.h`, `prm-regbits-24xx.h`, and `clockdomain.h`.
- Uses `omap2_prm_*` accessors and mask helpers from the companion header.

## Integration points
- `prm2xxx.c` and `prm3xxx.c` call these helpers for reset and powerdomain behavior.
- Clockdomain frameworks depend on the wake-dependency functions when wiring PM relationships.

## Risks
- Transition waiting is a busy-loop with microsecond delays and a fixed bailout constant.
- Wake-dependency clearing assumes the caller holds the powerdomain lock and that dependency tables are correct.
- Hard-reset code can return `-EEXIST` if deassert is requested twice and `-EBUSY` on timeout.

## Test/build signals
- Compile-time linkage into OMAP2 and OMAP3 PRM backends.
- Runtime signal through correct reset sequencing, PM transition completion, and wake-dependency bookkeeping.
