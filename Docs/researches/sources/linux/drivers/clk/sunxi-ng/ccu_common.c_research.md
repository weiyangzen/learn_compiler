# Research: sources/linux/drivers/clk/sunxi-ng/ccu_common.c

## Purpose
This file is the core registration and coordination layer for the modern SUNXI CCU subsystem. It handles shared locking, generic clock/reset registration, lock polling, and notifier-based PLL recovery logic.

## Important APIs/Data Structures
- `struct sunxi_ccu` bundles a descriptor, shared spinlock, and `struct ccu_reset`.
- `ccu_helper_wait_for_lock()` polls either `common->reg` or `common->lock_reg` based on `CCU_FEATURE_LOCK_REG`.
- `ccu_is_better_rate()` centralizes rate-selection policy, including `CCU_FEATURE_CLOSEST_RATE` and min/max rate filtering.
- `struct ccu_pll_nb` plus `ccu_pll_notifier_register()` implement post-rate-change PLL gate cycling.
- `sunxi_ccu_probe()`, `devm_sunxi_ccu_probe()`, and `of_sunxi_ccu_probe()` publish clocks and resets.

## Control Flow
- `sunxi_ccu_probe()` initializes the shared spinlock, assigns the common MMIO base and lock pointer to every `ccu_common`, registers every `clk_hw`, applies per-clock rate ranges, installs the DT clock provider, and finally registers a reset controller.
- Error handling unwinds registered clocks and the provider in reverse order.
- `devm_sunxi_ccu_probe()` wraps `sunxi_ccu_probe()` with devres-managed cleanup.
- `of_sunxi_ccu_probe()` provides the non-device-managed registration path for early OF users.
- The PLL notifier callback runs only on `POST_RATE_CHANGE`: it disables the gate, re-enables it, and waits for lock.

## Dependencies
- Linux common clock framework, device model, OF provider registration, reset controller APIs, and `readl_relaxed_poll_timeout`.
- Local gate/reset helpers and `ccu_common.h`.

## Integration Points
- Every modern SUNXI CCU platform driver in this subset calls `devm_sunxi_ccu_probe()`.
- Reset controller publication uses the same descriptor as clock publication, so consumers share one provider block.
- Notifier helpers are consumed by SoC-specific CPU PLL code such as the F1C100s driver.

## Risks
- A single shared spinlock is assigned to all clocks in a CCU instance; misuse of unlocked direct register writes elsewhere can race with helper ops.
- Registration order matters because the provider is added only after all clocks are registered.
- The PLL notifier assumes gating and ungating the PLL is a safe recovery path after every rate change.

## Test/Build Signals
- Build signal is successful export of the registration and notifier symbols in namespace `SUNXI_CCU`.
- Runtime signals are successful clock/reset provider registration, proper cleanup on probe failure, and stable PLL transitions when notifiers are used.
- Errors should surface as `Couldn't register clock...` messages or probe failures from provider/reset registration.
