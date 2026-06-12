# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_regs.h

## Purpose
Defines KCR MMIO register bases and register macros used by the PXP subsystem.

## Important APIs/data structures
Defines `GEN12_KCR_BASE`, `MTL_KCR_BASE`, `KCR_INIT()`, `KCR_INIT_ALLOW_DISPLAY_ME_WRITES`, `KCR_SIP()`, and `KCR_GLOBAL_TERMINATE()`.

## Control flow
No executable control flow. Macros compute `_MMIO()` register addresses from the selected KCR base.

## Dependencies
Includes `i915_reg_defs.h` for `_MMIO()` and `REG_BIT`.

## Integration points
Used by PXP core to enable display/ME writes, by session code to poll session-in-play and issue global termination, and by PM/HW init flows.

## Risks
Selecting the wrong KCR base for legacy versus media-tile platforms would write unrelated registers. These definitions are tightly coupled to `pxp->kcr_base`.

## Test/build signals
Runtime symptoms of bad register definitions include session state polling timeouts, failed PXP enable, and termination failures.
