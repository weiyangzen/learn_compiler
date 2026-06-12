# Research: sources/linux/drivers/net/wireless/ath/ath11k/debug.h

## Purpose
`debug.h` declares ath11k debug masks, logging APIs, debug stringification, config-gated debug dump prototypes/stubs, and the `ath11k_dbg()` macro used across the driver.

## Important APIs and data structures
- `enum ath11k_debug_mask` defines bitmasks for AHB, WMI, HTC, DP/HTT, MAC, boot, QMI, data, management, regulatory, testmode, HAL, PCI, DP TX/RX, CE, CFR, and CFR dumps.
- `ath11k_dbg_str()` maps each mask to a short printable subsystem name.
- `ath11k_info()`, `ath11k_err()`, and `ath11k_warn()` are annotated variadic logging APIs.
- `__ath11k_dbg()` and `ath11k_dbg_dump()` are real under `CONFIG_ATH11K_DEBUG` and inline stubs otherwise.
- `ath11k_dbg()` checks the global `ath11k_debug_mask` or tracepoint enablement before calling the implementation.

## Control flow
Call sites use `ath11k_dbg(ab, mask, ...)`. The macro avoids formatting work unless the mask is enabled or the tracepoint is active. If debug support is not compiled, the underlying debug and dump functions become no-ops, while info/error/warn helpers remain available.

## Dependencies
The header includes `trace.h` and `debugfs.h`, and references `struct ath11k_base`. It depends on `core.c` providing the exported `ath11k_debug_mask` module parameter.

## Integration points
All ath11k subsystems use this header for consistent diagnostics. The masks are consumed by `debug.c`, module parameters in `core.c`, and tracepoint checks. CFR and DBR paths use the CFR-specific masks for high-volume data and payload dumps.

## Risks
Adding a new mask requires updating `ath11k_dbg_str()` because the switch intentionally lacks a default to preserve compiler checking. Including `debugfs.h` from this common header increases dependency breadth. Stubbed debug dump behavior means code must not rely on dump side effects.

## Test/build signals
Compile with `CONFIG_ATH11K_DEBUG` enabled and disabled. Runtime validation is setting `debug_mask` to individual bits and observing subsystem-prefixed logs or tracepoint output without affecting normal info/error/warn paths.
