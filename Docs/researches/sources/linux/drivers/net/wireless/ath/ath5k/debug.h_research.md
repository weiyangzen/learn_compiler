# Research: sources/linux/drivers/net/wireless/ath/ath5k/debug.h

## Purpose

This header defines ath5k debug-level state, debug bit masks, conditional debug logging macros, and declarations or no-op stubs for debug instrumentation. It lets the rest of the driver call debug helpers regardless of whether `CONFIG_ATH5K_DEBUG` is enabled.

## Important APIs/Data Structures

- `struct ath5k_dbg_info` currently stores the active debug level bitmask in `level`.
- `enum ath5k_debug_level` defines categories such as reset, interrupts, mode, transmit, beacon, calibration, TX power, LED, DMA, ANI, descriptors, and all-level debugging.
- `ATH5K_DBG()` emits ratelimited debug messages when a level is enabled.
- `ATH5K_DBG_UNLIMIT()` emits non-ratelimited debug messages for paths that explicitly opt into full output.
- Debug helper declarations include `ath5k_debug_init_device()`, `ath5k_debug_printrxbuffs()`, `ath5k_debug_dump_bands()`, and `ath5k_debug_printtxbuf()`.

## Control Flow

- With `CONFIG_ATH5K_DEBUG`, debug calls test `ah->debug.level` against the requested level and route output through `ATH5K_PRINTK()` with function and line information.
- `ath5k_debug_init_device()` is declared for runtime debugfs setup and implemented in `debug.c`.
- Without `CONFIG_ATH5K_DEBUG`, the macros and helper functions are replaced with static inline no-op functions, keeping call sites simple and eliminating debugfs code.

## Dependencies

- The header forward-declares `struct ath5k_hw`, `struct sk_buff`, and `struct ath5k_buf`.
- Debug macros depend on `ATH5K_PRINTK()` from `ath5k.h`, `KERN_DEBUG`, `net_ratelimit()`, and compiler format-check attributes.
- `CONFIG_ATH5K_DEBUG` controls whether this header exposes real functions or no-op stubs.

## Integration Points

- `ath5k.h` includes this header so `struct ath5k_hw` can conditionally include `struct ath5k_dbg_info`.
- `base.c`, `attach.c`, `caps.c`, and `desc.c` use debug macros and helper calls for diagnostics.
- `debug.c` provides the real implementations and debugfs controls when built.
- Module parameter handling in `debug.c` initializes `ah->debug.level`, which these macros consult.

## Risks

- `ATH5K_DBG_UNLIMIT()` can produce high-volume logs in hot paths such as beacon and RX processing if enabled.
- No-op inline functions preserve compilation but also mean debugfs observability silently disappears when `CONFIG_ATH5K_DEBUG` is off.
- The macros evaluate `_sc` to access `debug.level`; callers must pass a valid initialized `struct ath5k_hw *` when debugging is enabled.
- Debug level values are ABI-like for users writing debugfs commands or using module parameters, so changing them can disrupt diagnostics.

## Test/Build Signals

- Build signal: both debug-enabled and debug-disabled builds must compile all call sites.
- Runtime signal: with debug enabled, changing debugfs `debug` bits should immediately affect `ATH5K_DBG()` output.
- Runtime signal: with debug disabled, normal driver operation should not reference `ah->debug` or create ath5k debugfs files from this interface.
- Failure signal: format warnings or invalid pointer dereferences in debug builds indicate misuse of the logging macros.
