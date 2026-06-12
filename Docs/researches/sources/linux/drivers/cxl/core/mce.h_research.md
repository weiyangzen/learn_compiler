# Research: sources/linux/drivers/cxl/core/mce.h

## Purpose
This header provides the compile-time interface for optional CXL MCE notifier registration. It exposes a real prototype when `CONFIG_CXL_MCE` is enabled and a stubbed `-EOPNOTSUPP` inline helper otherwise.

## Important APIs and Data Structures
The only API is `devm_cxl_register_mce_notifier(struct device *dev, struct notifier_block *mce_notifier)`.

There are no local data structures beyond standard include guards and the dependency on `struct notifier_block`.

## Control Flow
At build time, `#ifdef CONFIG_CXL_MCE` selects between two paths.

When enabled, callers link against the implementation in `mce.c`.

When disabled, callers still compile because the inline stub returns `-EOPNOTSUPP`, allowing call sites to treat MCE support as optional rather than having to wrap their own `#ifdef`s.

## Dependencies
The header depends on Linux notifier definitions and on `EOPNOTSUPP` being available through normal kernel include chains.

It is consumed by `mbox.c`, which uses the returned status to decide whether to warn that CXL MCE is unsupported.

## Integration Points
This header is the boundary that keeps MCE support optional while preserving a uniform call site in memdev-state creation.

Its stub behavior directly shapes `mbox.c` bring-up behavior by turning a disabled build option into a runtime-style capability result.

## Risks
The stub can make unsupported builds look like a runtime lack of capability rather than a hard configuration omission. That is intentional, but it means callers must not treat `-EOPNOTSUPP` as fatal.

Because the header hides the feature toggle behind one function name, any caller that forgets to inspect the return code may silently assume MCE coverage exists when it does not.

## Test and Build Signals
The main build signal is `CONFIG_CXL_MCE`.

There are no tests in this header; the visible runtime signal is whether callers receive success or `-EOPNOTSUPP`.
