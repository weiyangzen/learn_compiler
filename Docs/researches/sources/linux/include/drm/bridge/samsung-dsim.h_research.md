# Research: sources/linux/include/drm/bridge/samsung-dsim.h

## Purpose
This header exposes the shared Samsung DSIM MIPI DSI host/bridge data model. It supports multiple Exynos and i.MX hardware variants with a common probe/remove/PM API and variant-specific driver data.

## Important APIs/data structures
- State flags include `DSIM_STATE_ENABLED`, `DSIM_STATE_INITIALIZED`, `DSIM_STATE_CMD_LPM`, and `DSIM_STATE_VIDOUT_AVAILABLE`.
- `enum samsung_dsim_type` identifies supported controller variants and `samsung_dsim_hw_is_exynos()` classifies Exynos hardware.
- `struct samsung_dsim_transfer` tracks a DSI packet, completion, result, TX/RX progress, payload pointer, and list node.
- `struct samsung_dsim_driver_data` describes variant register offsets, feature bits, clocks, frequency limits, wait timings, bit positions, PLL field offsets, register values, PLL input range, and PLL M range.
- `struct samsung_dsim_host_ops` allows platform-specific host registration, attach/detach, and TE IRQ handling.
- `struct samsung_dsim_plat_data` selects hardware type and host ops.
- `struct samsung_dsim` is the shared runtime object containing DSI host, DRM bridge, mode, MMIO base, PHY/clock/regulator/IRQ/GPIO resources, clock rates, lanes, format, state, brightness property, transfer list, driver/platform data, and private data.
- Exports are `samsung_dsim_probe()`, `samsung_dsim_remove()`, and `samsung_dsim_pm_ops`.

## Control flow
Platform drivers call `samsung_dsim_probe()` and later `samsung_dsim_remove()`. Probe creates a DSI host and DRM bridge around `struct samsung_dsim`, then uses variant data to program clocks, PLL, lanes, and registers. Packet transfers are queued on `transfer_list`, protected by `transfer_lock`, and completed through IRQ-driven `completion` objects. PM paths use `samsung_dsim_pm_ops`.

## Dependencies
The header includes GPIO, regulator, DRM atomic helper, bridge, MIPI DSI, and OF headers. It uses Linux clocks, PHYs, completions, spinlocks, lists, IRQ return types, and DRM bridge/host objects through these dependencies and transitive includes.

## Integration points
It integrates platform resources, MIPI DSI host operations, DRM bridge chains, panel attach/detach, tearing-effect GPIO/IRQ handling, regulators, clocks, PHYs, and optional brightness properties. Variant tables are the key point for sharing one implementation across Exynos and i.MX DSIM hardware.

## Risks
The public `struct samsung_dsim` exposes many implementation fields, increasing coupling between common and platform code. Variant bit offsets and timing constants must match hardware exactly. Transfer-list locking and completion ordering are critical. Misconfigured PLL ranges or lane/format values can cause link bring-up failures.

## Test/build signals
Build signals include successful compilation of Samsung DSIM platform drivers and availability of PM ops. Runtime signals include probe success, MIPI DSI device attach, working command/video transfers, TE IRQ operation, stable suspend/resume, and correct mode output across listed hardware variants.
