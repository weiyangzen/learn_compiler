# Research: sources/linux/drivers/net/wireless/ath/ath9k/hw-ops.h

## Purpose

This header provides inline dispatch wrappers for ath9k hardware operation tables. It gives driver and hardware code stable helper names while routing calls through `struct ath_hw_ops` and `struct ath_hw_private_ops`, with optional guards for callbacks that are not implemented by every hardware family or build configuration.

## Important APIs/Data Structures

- Public operation wrappers dispatch through `ath9k_hw_ops(ah)` for PCI power save, RX enable, descriptor linking, calibration, ISR retrieval, TX descriptor setup/processing, duration extraction, antenna diversity, TX99, Bluetooth antenna diversity, and spectral-related hardware operations declared in `struct ath_hw_ops`.
- Private operation wrappers dispatch through `ath9k_hw_private_ops(ah)` for hang checks, RF programming, spur mitigation, RF registers, baseband init, channel registers, INI processing, OLC, RF mode, PHY inactive, delta slope, RF bus arbitration, chainmask restore, ANI control, noise-floor reads, calibration setup, fast channel change, radar parameters, PLL computation, mode-gain initialization, and ANI INI caching.
- The wrappers depend on the accessor functions in `hw.h`: `ath9k_hw_ops()` and `ath9k_hw_private_ops()`.

## Control Flow

- Callers include this header and call a named inline helper such as `ath9k_hw_calibrate()` or `ath9k_hw_process_ini()`.
- The helper immediately forwards to the callback currently installed in the `struct ath_hw` operation table.
- Some helpers first check runtime state or callback presence. For example, PCI power save returns if ASPM is disabled, optional TX99 power/Bluetooth/radar/mode-gain/ANI-cache/OLC/restore-chainmask callbacks are skipped when absent, and `ath9k_hw_set_rf_regs()` returns success if no callback is installed.

## Dependencies

- Includes `hw.h` for `struct ath_hw`, operation table definitions, channel/calibration/radar types, and configuration guards.
- Assumes hardware family attach code has populated required callbacks before wrappers are called.
- Optional Bluetooth helpers are compiled only when `CONFIG_ATH9K_BTCOEX_SUPPORT` is enabled.

## Integration Points

- `hw.c` uses these wrappers during attach, reset, channel change, calibration, radar setup, and generic timer/interrupt flows.
- Hardware family files populate the operation tables so this header can keep common code independent of AR9002 versus AR9003 implementations.
- Higher-level HTC code indirectly uses these wrappers through hardware functions such as RX enable and calibration after `ath9k_hw_init()` has attached hardware-specific ops.

## Risks

- Many wrappers do not check for NULL callbacks. Required operation-table entries must be installed during attach or the kernel will dereference NULL.
- Optional no-op behavior can hide unsupported functionality; for example, absent RF register setup returns success by design.
- Inline wrappers make call sites look direct, so changes to callback semantics can affect many reset/calibration paths without an obvious local diff.
- Build-conditional Bluetooth wrappers change API availability depending on configuration.

## Test/Build Signals

- Build signal: all operation names must match `struct ath_hw_ops` and `struct ath_hw_private_ops` fields in `hw.h`.
- Attach signal: hardware-family attach functions must populate every required callback before reset or runtime operations call these wrappers.
- Runtime signal: reset/channel/calibration paths should exercise private wrappers without NULL dereferences.
- Optional callback signal: devices lacking optional features should continue cleanly through guarded wrappers.
- Configuration signal: Bluetooth coexistence builds should compile the extra wrappers and non-BT builds should not require those callbacks.
