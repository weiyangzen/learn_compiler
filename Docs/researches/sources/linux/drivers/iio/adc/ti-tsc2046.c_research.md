# Research: sources/linux/drivers/iio/adc/ti-tsc2046.c

## Purpose

This SPI IIO driver exposes the ADC channels of the TI TSC2046E touchscreen controller. It supports direct reads, triggered buffered sampling, per-channel settling and oversampling configuration, internal or external reference scaling, and a PENIRQ-driven trigger that is rate-limited by an hrtimer state machine.

## Important APIs/Data Structures

- `struct tsc2046_adc_priv` holds SPI state, trigger/timer state, scan buffers, per-channel layout, TX/RX atom buffers, timing calculations, VREF data, and per-channel config.
- `struct tsc2046_adc_atom` models the packed command byte plus 16-bit response word used in the SPI stream.
- `struct tsc2046_adc_group_layout` records each active channel group's offset, sample count, and skipped settling samples.
- `enum tsc2046_state` drives IRQ enable/disable and polling transitions.
- `tsc2046_adc_info` exposes direct raw reads and scan-mode updates.

## Control Flow

Probe validates SPI speed, forces mode 0, allocates the IIO device, reads optional external `vref`, parses child-node `settling-time-us` and `oversampling-ratio`, performs a dummy read to discover effective SPI speed, allocates worst-case scan buffers, requests the PENIRQ with `IRQF_NO_AUTOEN`, creates an IIO trigger, initializes the hrtimer state machine, sets up a triggered buffer, assigns the trigger as default, and registers the IIO device. Direct reads allocate temporary atom buffers, emit repeated channel commands, skip settling samples, average oversamples, and power down on the final command. Buffered scan-mode setup lays out all active channel groups in the shared TX/RX buffer. IRQ and timer callbacks alternate between disabling PENIRQ while polling, re-enabling it after minimum polls, and stopping after extended polls.

## Dependencies

The driver depends on SPI, IIO triggers and triggered buffers, hrtimers, spinlocks, mutexes, regulators, firmware child nodes, unaligned big-endian helpers, and delay/unit helpers.

## Integration Points

It binds to OF compatible `ti,tsc2046e-adc` and SPI ID `tsc2046e-adc`. The SPI IRQ is the touchscreen PENIRQ line and becomes the source for the driver's own trigger. Firmware may tune per-channel settling and oversampling.

## Risks

The trigger source is affected by sampling the X channel itself, so the state machine carefully disables IRQs around trigger polls; changes can cause interrupt storms or missed samples. Buffer size depends on SPI speed, settling time, and oversampling ratio and is capped at one page. `tsc2046_adc_reenable_trigger()` subtracts scan time from interval, so bad timing estimates could underflow behavior. Direct reads allocate per-call buffers and can return `-ENOSPC` if requested timing needs too many samples.

## Test/Build Signals

Build signals include SPI, IIO trigger, hrtimer, and regulator support. Runtime signals include probe rejection for excessive SPI clock, correct VREF selection, raw reads with averaging, scan buffer setup warnings if scan time exceeds interval, PENIRQ-triggered buffered samples, and stable transition between shutdown, standby, poll, and IRQ-disabled states.

