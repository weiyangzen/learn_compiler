# Research: sources/linux/drivers/crypto/ccree/cc_pm.c

## Purpose
This file implements the CryptoCell runtime power-management hooks. It powers the clock off during autosuspend, restores hardware state on resume, and exposes thin wrappers used by the request manager to bracket request submission with runtime PM references.

## Important APIs/Data Structures
- `cc_pm_suspend`: tears down register programming with `fini_cc_regs`, sets `HOST_POWER_DOWN_EN`, and disables the device clock.
- `cc_pm_resume`: re-enables the clock, waits for reset completion, clears `HOST_POWER_DOWN_EN`, reinitializes registers, rechecks FIPS state, and rebuilds hash constants in SRAM by calling `cc_init_hash_sram`.
- `ccree_pm`: `dev_pm_ops` instance exported when `CONFIG_PM` is enabled.
- `cc_pm_get` / `cc_pm_put_suspend`: wrappers around `pm_runtime_get_sync` and `pm_runtime_put_autosuspend`.

## Control Flow
- Request-submission code calls `cc_pm_get` before touching the hardware queue and pairs it with `cc_pm_put_suspend` after completion processing.
- On autosuspend, `cc_pm_suspend` executes a minimal orderly shutdown: deprogram registers, assert power-down, stop the clock.
- On resume, `cc_pm_resume` reverses that sequence and performs the driver-specific reinitialization that software cannot assume survives power gating.

## Dependencies
- Linux runtime PM and clock APIs.
- Driver helpers from `cc_driver.h` for register reinit and reset polling.
- `cc_hash.h` for `cc_init_hash_sram`.
- `cc_fips.h` for deferred FIPS error handling after resume.

## Integration Points
- `cc_request_mgr.c` relies on `cc_pm_get` and `cc_pm_put_suspend` to keep the device awake while queued requests are live.
- `cc_hash.c` depends indirectly on this file because all hash SRAM constants are lost across power-down and must be repopulated here.

## Risks
- `cc_pm_resume` does not check the return value of `cc_init_hash_sram`; a resume-time SRAM reinitialization failure could surface later as algorithm failures rather than a clear PM error.
- The suspend path assumes `fini_cc_regs` plus `HOST_POWER_DOWN_EN` is sufficient for a clean shutdown. If additional state must be drained first, completions or queue accounting can desynchronize.
- `cc_pm_get` converts negative `pm_runtime_get_sync` returns into balanced no-idle puts, so callers correctly avoid leaking references, but submission still fails hard when PM is unhealthy.

## Test/Build Signals
- Build signal is compile-time linkage of `ccree_pm` and the PM wrappers when `CONFIG_PM` is enabled.
- Runtime signal requires suspend/resume coverage with live crypto traffic followed by post-resume hash operations, since hash SRAM restoration is a key side effect.
- Error-path testing should include forced clock-enable failure and reset-timeout scenarios.
