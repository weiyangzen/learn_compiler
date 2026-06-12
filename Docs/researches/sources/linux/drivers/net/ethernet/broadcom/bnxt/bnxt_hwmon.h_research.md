# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_hwmon.h

## Purpose
`bnxt_hwmon.h` provides the compile-time interface for bnxt hwmon support. It exposes real lifecycle functions when `CONFIG_HWMON` is enabled and no-op inline stubs otherwise.

## Important APIs/Data Structures
- With `CONFIG_HWMON`, it declares `bnxt_hwmon_notify_event`, `bnxt_hwmon_uninit`, and `bnxt_hwmon_init`.
- Without `CONFIG_HWMON`, the same functions are defined as empty static inline functions, allowing caller code to be unconditional.

## Control Flow
- There is no runtime control flow when hwmon is enabled beyond the external function calls.
- In non-hwmon builds, calls compile into no-ops and all thermal sysfs registration/notification behavior is absent.

## Dependencies
- Depends on a visible `struct bnxt` declaration from include order.
- Depends on the `CONFIG_HWMON` Kconfig symbol to select declarations versus stubs.

## Integration Points
- Included by bnxt init, teardown, and async-event code that wants to initialize, unregister, or notify hwmon without wrapping each call in `#ifdef CONFIG_HWMON`.
- Implemented by `bnxt_hwmon.c` in hwmon-enabled builds.

## Risks
- Callers must not rely on side effects from hwmon functions in builds where `CONFIG_HWMON` is disabled.
- Stub signatures must remain identical to the real functions to prevent configuration-specific build failures.

## Test/Build Signals
- Build both with and without `CONFIG_HWMON` to verify the real declarations and no-op stubs remain compatible.
- Runtime validation for the disabled case is simply that the driver loads without hwmon registration attempts.
