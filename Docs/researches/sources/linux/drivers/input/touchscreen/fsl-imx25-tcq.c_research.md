# Research: sources/linux/drivers/input/touchscreen/fsl-imx25-tcq.c

## Purpose

This file implements the Freescale i.MX25 Touchscreen Conversion Queue driver. It programs the SoC ADC queue for a four-wire resistive touchscreen, handles pen-detect and FIFO interrupts, averages samples, applies pen thresholds, and reports single-touch X/Y events.

## Important APIs/Data Structures

- `struct mx25_tcq_priv` holds queue and core regmaps, input device, mode, sampling/debounce/settling parameters, clock, IRQ, and device pointer.
- `imx25_setup_queue_cfgs()` programs ADC queue configurations for precharge, touch detect, X measurement, and Y measurement.
- `imx25_setup_queue_4wire()` writes the conversion queue item sequence and calculates expected samples.
- `mx25_tcq_irq()` is the hard IRQ handler for pen detect, FIFO ready, and error status.
- `mx25_tcq_irq_thread()` drains FIFO samples and calls `mx25_tcq_create_event_for_4wire()`.
- `mx25_tcq_open()` initializes hardware and enables touch detection; `mx25_tcq_close()` stops queue/IRQs/clock.

## Control Flow

Probe maps queue registers, parses DT properties, creates a regmap, obtains IRQ, allocates input, gets core regmap and clock from the parent `mx25_tsadc`, requests a threaded IRQ, and registers input. Opening enables the IPG clock, calculates debounce and settling counters from clock rate, resets queue/FIFO, configures ADC queue items for four-wire operation, sets watermark and debounce registers, enables repeat queue mode, then precharges and enables pen detection. The hard IRQ handles FIFO/error/pen bits: errors reset touch detection, pen down disables pen IRQ and starts the queue, FIFO-ready disables FIFO IRQ and wakes the thread. The thread reads a sample count rounded down to a multiple of configured samples, decodes FIFO item IDs into pre-touch, X, Y, and post-touch values, reports a press when both touch-detect samples are below threshold, reports release when both are above threshold, or keeps sampling during bounce. Close stops queue, masks IRQs, and disables the clock.

## Dependencies

- i.MX25 TSADC MFD definitions and parent data (`struct mx25_tsadc`).
- Regmap MMIO for queue and core registers.
- Clock framework for ADC timing calculations.
- OF compatible `fsl,imx25-tcq`.
- Linux input core.

## Integration Points

- Device tree must provide `fsl,wires`; only four-wire mode is supported.
- Optional DT properties `fsl,pen-threshold`, `fsl,settling-time-ns`, and `fsl,pen-debounce-ns` tune sampling behavior.
- The driver is a child of the i.MX25 TSADC MFD and uses the parent's core registers and clock.

## Risks

- Only four-wire mode is implemented; other `fsl,wires` values fail probe.
- FIFO sample parsing depends on exact item IDs and sample grouping; dropped or reordered samples abort event creation.
- Touch threshold logic can bounce between more sampling and release if hardware noise crosses only one threshold sample.
- Timing calculations depend on parent clock rate and register field limits.

## Test/Build Signals

- Build signal: `module_platform_driver(mx25_tcq_driver)` registers the platform child.
- Probe signal: MMIO regmap, parent core regmap/clock, IRQ request, and input registration must succeed.
- Runtime signal: pen-down IRQ should start queue conversion; FIFO-ready should produce ABS_X/ABS_Y and BTN_TOUCH.
- Close signal: queue stop, IRQ masks, and clock disable should leave hardware idle.
