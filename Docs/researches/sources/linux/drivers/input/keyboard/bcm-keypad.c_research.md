# Research: sources/linux/drivers/input/keyboard/bcm-keypad.c

## Purpose
This platform driver supports Broadcom keypad controller hardware for up to an 8x8 matrix. It programs memory-mapped keypad registers from device-tree properties, handles matrix interrupts, and reports key press/release events through the input matrix-keypad framework.

## Important APIs/Data Structures
- `struct bcm_kp`: stores the input device, register base, optional peripheral clock, matrix dimensions, IRQ, and precomputed register values (`kpcr`, `kpior`, `kpemr`, `imr0_val`, `imr1_val`).
- Register macros describe keypad control, I/O direction, edge mode, status, interrupt mask/clear/status offsets, row/column widths, debounce filters, and pull mode.
- `bcm_kp_matrix_key_parse_dt()` translates matrix dimensions and Broadcom-specific DT properties into hardware configuration values.

## Control Flow
Probe allocates state and an input device, sets EV_KEY and optional EV_REP, parses DT matrix properties, builds the keymap, maps registers, configures/enables an optional clock, stops the hardware into a known state, requests a threaded IRQ, and registers the input device.

`bcm_kp_open()` starts the controller by writing edge mode, interrupt masks, I/O configuration, and enabling the keypad. The threaded IRQ reads status registers, derives row/column positions, reports changed keys, clears interrupts, and syncs input. `bcm_kp_close()` disables the controller.

## Dependencies
- Platform device and OF matching with compatible `brcm,bcm-keypad`.
- Matrix keypad helpers, MMIO accessors, optional clock framework, and interrupt handling.
- DT properties include standard matrix keypad dimensions/keymap plus `status-debounce-filter-period`, `col-debounce-filter-period`, `row-output-enabled`, `pull-up-enabled`, `autorepeat`, and optional `clock-frequency`.

## Integration Points
- Registers a platform driver named `bcm-keypad`.
- Produces a host-bus input device named from `pdev->name`.
- Uses open/close callbacks so the hardware is active only while the input device is opened.

## Risks
- The controller supports at most 8 rows and 8 columns; invalid DT dimensions or debounce values produce probe failures.
- Interrupt status decoding depends on row/column output mode and pull mode matching the board wiring.
- Optional clock rate rounding can fail or produce a rate different from requested.
- There is no explicit remove-time clock disable action in the visible probe path, so cleanup relies on input close/devres lifetime and prior stop state.

## Test/Build Signals
- Build needs platform, OF, clock, input, and matrix-keypad support.
- Runtime validation should check register programming at open, both-edge IRQ reporting, correct keymap positions, debounce property bounds, and no stuck keys after close/reopen.
