# Research: sources/linux/drivers/input/keyboard/tegra-kbc.c

## Purpose

This file implements the NVIDIA Tegra matrix keyboard controller driver. It configures KBC pins, handles FIFO and wake interrupts, filters ghosting, supports optional Fn keymap translation, and reports matrix key events.

## Important APIs/Data Structures

- `struct tegra_kbc` is the main state object: device resources, pin config, input device, IRQ, spinlock, timing parameters, keymap, current pressed keys, wake state, timer, clock, reset, and hardware limits.
- `struct tegra_kbc_hw_support` distinguishes Tegra20/30 16x8 hardware from Tegra114 11x8 hardware.
- `struct tegra_kbc_pin_cfg` maps each KBC GPIO to row, column, or ignored role.
- `tegra_kbc_report_keys()` reads FIFO entries, applies ghost filtering and Fn translation, and reports press/release deltas.
- `tegra_kbc_keypress_timer()` polls until all keys are released after an interrupt.

## Control Flow

Probe selects hardware support from OF match data, parses DT debounce/repeat/wakeup/ghost-filter and pin arrays, validates pin config, gets IRQ, input device, MMIO, clock, and reset, computes repoll delay, builds the keymap, requests an initially disabled IRQ, registers input, and enables wakeup. Opening the input device enables clock, resets the controller, configures pins and wake masks, programs repeat/debounce/FIFO interrupts, clears stale FIFO entries, and enables IRQ. The ISR clears interrupt status; FIFO interrupts disable further FIFO IRQs and arm the timer, while keypress interrupts record wake cause. The timer reports current keys repeatedly until no keys remain, then releases cached keys and re-enables FIFO interrupts. Suspend reconfigures wake mode or stops the controller; resume restores normal FIFO operation and may synthesize a wake key.

## Dependencies

The driver depends on OF properties, platform MMIO/IRQ resources, clocks, reset controls, timers, spinlocks, matrix-keypad helpers, and Linux input core.

## Integration Points

It binds to `nvidia,tegra20-kbc`, `nvidia,tegra30-kbc`, and `nvidia,tegra114-kbc`. DT supplies `linux,keymap`, `nvidia,kbc-row-pins`, `nvidia,kbc-col-pins`, optional debounce/repeat delays, wakeup properties, and ghost-filter request.

## Risks

Pin configuration validation is central; wrong row/column arrays corrupt all scan codes. Ghost filtering suppresses entire scan iterations and can hide real combinations. Wake handling changes timeout and interrupt modes, so suspend/resume ordering is delicate. `use_fn_map` and `wakeup_key` exist in state but are not populated in the visible DT parser here, making those paths dependent on omitted or future configuration.

## Test/Build Signals

Signals include OF match data selection, valid pin arrays, keymap build success, IRQ disabled until open, FIFO interrupt followed by timer polling, release of cached keys when FIFO empties, ghost-filter behavior with three-key combinations, and wake interrupt behavior across suspend/resume.
