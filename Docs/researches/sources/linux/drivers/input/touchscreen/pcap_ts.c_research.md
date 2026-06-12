# Research: sources/linux/drivers/input/touchscreen/pcap_ts.c

## Purpose

This file implements a touchscreen driver for the Motorola PCAP2 PMIC used on EZX platforms. It uses the PCAP MFD ADC interface to alternate pressure and coordinate measurements and reports single-touch X/Y/pressure events.

## Important APIs/Data Structures

- `struct pcap_ts` stores the parent `pcap_chip`, input device, delayed work, last X/Y/pressure values, and current ADC touchscreen read state.
- `pcap_ts_event_touch()` starts the sampling state machine when a PCAP touch IRQ arrives.
- `pcap_ts_work()` programs touchscreen mode bits and starts asynchronous ADC conversion.
- `pcap_ts_read_xy()` is the ADC callback that advances pressure/XY/standby states and reports input.
- PM callbacks set low-power reference mode on suspend and restore current touchscreen mode on resume.

## Control Flow

Probe allocates state and input, gets the parent PCAP device, initializes delayed work, puts the ADC touchscreen block in non-touchscreen mode, registers the input device, and requests the PCAP touchscreen IRQ. Opening sets standby mode and schedules work to program it. The touch IRQ changes standby to pressure mode and schedules immediate work. The ADC callback records pressure first, then schedules XY conversion. XY results outside fixed 0..1023 bounds are treated as release and return to standby; valid results report coordinates, touch down, pressure, and schedule another pressure read after 20 ms. Close cancels work and sets non-touchscreen mode.

## Dependencies

The driver depends on the EZX PCAP MFD API, asynchronous ADC conversions, delayed work, platform devices, IRQs, input core, and optional PM support.

## Integration Points

It binds as platform driver `pcap-ts` under a PCAP MFD parent. It requests `PCAP_IRQ_TS` through `pcap_to_irq()` and uses `pcap_set_ts_bits()`/`pcap_adc_async()` for hardware operation. Userspace sees a host-bus input device named `pcap-touchscreen`.

## Risks

The sampling state machine is asynchronous and work-based, so close/remove must cancel delayed work before freeing state. Pressure readings are documented as unreliable and only accepted inside strict bounds. Coordinate bounds also determine release, which may misclassify edge touches. Suspend writes low-power reference bits without checking input open state.

## Test/Build Signals

Build requires EZX PCAP MFD and input support. Runtime validation should cover touch IRQ startup, pressure-to-XY sequencing, edge-coordinate release detection, repeated sampling cadence, close cancellation, remove cleanup, and suspend/resume register programming.
