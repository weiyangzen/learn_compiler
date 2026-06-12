# Research: sources/linux/drivers/mfd/ucb1x00-ts.c

## Purpose
This file implements a touchscreen input driver for UCB1x00-based resistive touch panels. It registers as a UCB1x00 child driver, uses the UCB ADC and touchscreen control registers to sample X/Y/pressure, and reports Linux input events.

## Important APIs/Data Structures
- `struct ucb1x00_ts` holds the input device, parent UCB device, IRQ locking state, wait queue, sampling kthread, panel resistance-derived axis ranges, and ADC sync mode.
- Sampling helpers switch the chip among interrupt, pressure, X-position, Y-position, X-resistance, and Y-resistance modes.
- `ucb1x00_thread()` is the sampling thread that performs ADC reads and reports input events.
- `ucb1x00_ts_irq()` disables the pen interrupt and wakes the thread.
- Input open/close callbacks allocate/free the pen IRQ and start/stop the sampling thread.
- Module parameter `adcsync` selects synchronous ADC mode.

## Control Flow
On child add, the driver allocates `struct ucb1x00_ts` and an input device, records whether ADC sync mode is requested, measures X and Y resistance using the parent ADC helpers, sets absolute axis parameters, registers the input device, and stores the touchscreen state in `dev->priv`.

When the input device is opened, the driver requests the `UCB_IRQ_TSPX` nested IRQ with a platform-specific edge polarity, measures resistance again, and starts `ucb1x00_thread()`. The interrupt handler disables further pen interrupts and wakes the thread. The thread enables the ADC, reads X, Y, and pressure, returns the chip to interrupt mode, disables ADC access, waits briefly, and then checks whether the pen remains down. It emits press/move samples while down and emits a release event after the last valid sample when the pen goes up. On close, the thread is stopped, the IRQ is freed, and touchscreen control is disabled.

## Dependencies
- UCB1x00 core exported ADC, register, I/O, and child-driver APIs.
- Linux input subsystem, IRQ APIs, kthreads, freezer integration, wait queues, and module parameters.
- Collie platform definitions and `machine_is_collie()` special cases for TC35143 wiring.

## Integration Points
- Registered through `ucb1x00_register_driver()` and instantiated by the UCB core for every UCB1x00 device.
- Consumes the core-provided nested interrupt base and specifically uses `UCB_IRQ_TSPX`.
- Reports standard input events: `ABS_X`, `ABS_Y`, `ABS_PRESSURE`, and `BTN_TOUCH`.
- Shares the UCB ADC with other users through the core ADC mutex.

## Risks
- Sampling lacks sophisticated filtering by design, so noisy panels rely on userspace filtering.
- ADC reads have no timeout in the core, so hardware failure can block the sampling thread.
- The Collie-specific path mixes GPIO writes and touchscreen modes, increasing platform-specific maintenance risk.
- `ucb1x00_ts_open()` returns `-EFAULT` for kthread start failure rather than preserving the underlying `PTR_ERR()`.
- Axis maximums are derived from resistance readings at probe/open time, so bad readings can produce poor input ranges.

## Test/Build Signals
- Build requires UCB1x00 core, input, kthread/freezer support, and the architecture headers that provide Collie machine detection.
- Runtime signals are a registered input device named `Touchscreen panel` and nested pen IRQ activity.
- Testing should cover pen down/up events, long press movement, open/close cycles, ADC sync mode, suspend freezer interaction, and Collie versus non-Collie polarity paths where applicable.
