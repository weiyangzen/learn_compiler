# Research: sources/linux/drivers/clk/bcm/clk-iproc-armpll.c

## Purpose
This file implements the shared iProc ARM PLL clock provider used by multiple Broadcom SoCs. It is primarily a readback-style driver: it decodes the currently selected PLL policy and divider state to report the effective ARM clock rate.

## Important APIs/data structures
- `struct iproc_arm_pll`: private state containing the MMIO base, `clk_hw`, and cached rate.
- Helper functions `__get_fid()`, `__get_mdiv()`, and `__get_ndiv()`: decode active frequency policy, post-divider, and multiplier fields from several registers.
- `iproc_arm_pll_recalc_rate()`: derives the effective output from parent rate, pdiv, ndiv, and mdiv while handling bypass and unlocked states.
- `iproc_armpll_setup()`: shared early-init helper that maps registers, registers the `clk_hw`, and publishes the provider.

## Control flow
`iproc_armpll_setup()` allocates the private object, maps the register block, resolves the optional parent clock, registers the hardware clock, and adds an OF provider. At runtime, `recalc_rate()` checks for bypass mode first, then confirms the PLL is locked, reads the pre-divider, multiplier, and post-divider through the helper functions, and computes the resulting ARM rate. `__get_fid()` chooses the active frequency ID by reconciling override policy registers with the live debug register, and `__get_mdiv()` chooses the correct post-divider source depending on whether the ARM clock comes from the crystal, system clock, or one of the PLL channels.

## Dependencies
- Common clock framework `clk_hw` APIs.
- Early OF MMIO mapping and provider registration.
- Shared declarations from `clk-iproc.h`.
- The specific iProc ARM PLL register layout assumed by the helper functions.

## Integration points
- Consumed indirectly by SoC wrapper files such as `clk-bcm63xx.c`, `clk-cygnus.c`, and `clk-hr2.c`.
- Bridges Broadcom platform-specific ARM PLL hardware into a common clock provider without requiring a per-SoC imperative driver.
- Relies on parent-clock information from DT to turn divider state into an absolute rate.

## Risks
- The logic spans several policy and debug registers, and the meaning of the effective ARM source changes with the active frequency ID, so decoding mistakes are easy to make.
- An unlocked PLL reports rate 0, which is safe but can hide intermittent hardware-state issues.
- This implementation only reports state; if firmware or boot ROM changes PLL programming behind Linux's back, the reported rate will change without explicit notification.

## Test/build signals
- Build signal: compilation validates the register-decoding logic against the shared helper declarations and common-clock APIs.
- Boot signal: wrapper drivers should be able to publish ARM PLL clocks very early through `iproc_armpll_setup()`.
- Functional signal: the reported rate should track the active policy and divider configuration, including correct behavior in bypass or unlocked states.
