# Research: sources/linux/drivers/iio/adc/xilinx-xadc-core.c

## Purpose

This file is the core Xilinx XADC/System Monitor IIO driver. It supports Zynq PS XADC access through asynchronous FIFOs and AXI XADC/System Management Wizard variants, exposing raw channels, scale/offset, sampling frequency, threshold events, and buffered capture where supported.

## Important APIs/Data Structures

- `struct xadc` is declared in `xilinx-xadc.h` and stores MMIO state, clock, variant ops, cached thresholds, trigger pointers, buffer data, external mux mode, locks, and completion.
- `struct xadc_ops` abstracts register read/write, setup, interrupt handling, alarm updates, DCLK rate, flags, device type, and temperature conversion constants.
- `xadc_zynq_ops`, `xadc_7s_axi_ops`, and `xadc_us_axi_ops` select hardware-specific register access and setup paths.
- `xadc_info` wires raw reads, sample-rate writes, event callbacks from `xilinx-xadc-events.c`, and scan-mode updates.

## Control Flow

Probe selects variant ops from OF data, obtains an optional IRQ, allocates IIO state, maps registers, parses firmware channel and external-mux configuration, sets up triggered buffers and triggers for buffered variants, enables the clock, clamps sample rate to 150 kSPS, registers interrupts, runs hardware-specific setup, caches threshold registers, programs configuration and bipolar input modes, returns to continuous non-buffered sequencing, and registers the IIO device. Raw reads reject active buffers, read the selected ADC register, shift/sign-extend the value, and compute scale or temperature offset. Buffered preenable programs the sequencer from `active_scan_mask`; the trigger handler reads active channels and pushes the scan.

## Dependencies

The driver depends on platform MMIO, clocks, IRQs, completions, delayed work, firmware properties, IIO buffer/trigger/event APIs, and the local XADC event/header files.

## Integration Points

OF compatibles include `xlnx,zynq-xadc-1.00.a`, `xlnx,axi-xadc-1.00.a`, and `xlnx,system-management-wiz-1.3`. Firmware child `xlnx,channels` nodes select VP/VN and VAUX inputs and bipolar mode. Userspace sees direct IIO channels, optional threshold events, optional triggers, and writable sampling frequency.

## Risks

Zynq FIFO register access is interrupt/completion driven and can fail on timeout. Level-sensitive alarms require temporary masking and delayed unmasking. Sequencer mode depends on external mux and active aux channel grouping; wrong masks affect sampled channels. Over-high sample rates can produce interrupt storms, so the clamp is a critical safety path.

## Test/Build Signals

Build signal is `module_platform_driver(xadc_driver)` and shared event symbols resolving from `xilinx-xadc-events.c`. Runtime signals include successful variant setup, threshold cache reads, raw channel reads, sample-rate read/write, triggered scans, and threshold events when an IRQ is present.
