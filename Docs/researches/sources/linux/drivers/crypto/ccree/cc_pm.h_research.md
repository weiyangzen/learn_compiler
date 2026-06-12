# Research: sources/linux/drivers/crypto/ccree/cc_pm.h

## Purpose
This header exposes the runtime power-management API used by the CryptoCell driver and provides no-op stubs when kernel PM support is disabled.

## Important APIs/Data Structures
- `CC_SUSPEND_TIMEOUT`: suspend-related timing constant exported to consumers.
- PM-enabled declarations:
  - `extern const struct dev_pm_ops ccree_pm`
  - `int cc_pm_get(struct device *dev)`
  - `void cc_pm_put_suspend(struct device *dev)`
- PM-disabled inline fallbacks make `cc_pm_get` return `0` and `cc_pm_put_suspend` a no-op.

## Control Flow
- With `CONFIG_PM`, callers link against the real implementations in `cc_pm.c`.
- Without `CONFIG_PM`, call sites compile unchanged but power-management bracketing collapses to trivial stubs.

## Dependencies
- Includes `cc_driver.h` for device and driver type visibility.
- Depends on `CONFIG_PM` compile-time configuration.

## Integration Points
- `cc_request_mgr.c` includes this header and calls the wrappers before submission and after completion.
- Driver probe code outside this subset likely attaches `ccree_pm` to the platform/AMBA driver object.

## Risks
- The stubbed-out non-PM path is convenient, but it can hide assumptions in callers that only fail when runtime PM is later enabled.
- `CC_SUSPEND_TIMEOUT` is defined here but not consumed in the listed subset; if external code depends on it, mismatched expectations can produce resume latency issues.

## Test/Build Signals
- Build signal is straightforward: both `CONFIG_PM=y` and `CONFIG_PM=n` configurations should compile.
- Runtime signal differs by config: PM-enabled builds should exercise autosuspend/resume; PM-disabled builds should prove the wrappers are harmless and not required for functional crypto operation.
