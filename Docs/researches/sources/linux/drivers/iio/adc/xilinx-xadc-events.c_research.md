# Research: sources/linux/drivers/iio/adc/xilinx-xadc-events.c

## Purpose

This file implements threshold event handling for the Xilinx XADC core driver. It translates hardware alarm bits into IIO events and provides the IIO callbacks for reading and writing event enables, thresholds, and temperature hysteresis.

## Important APIs/Data Structures

- `xadc_handle_events()` is called by hardware-specific interrupt handlers with a bitmap of active alarm events.
- `xadc_read_event_config()` and `xadc_write_event_config()` expose `xadc->alarm_mask` through IIO event enable sysfs attributes.
- `xadc_read_event_value()` and `xadc_write_event_value()` access cached threshold registers and the special temperature hysteresis value.
- Helpers map event bits to channels, channels to alarm masks, and channel/direction pairs to threshold register offsets.

## Control Flow

Interrupt handlers in the core pass active alarm bits to `xadc_handle_events()`, which iterates set bits and calls `xadc_handle_event()`. Temperature and over-temperature alarms are pushed as rising threshold events; voltage alarms are pushed as either-direction threshold events because the hardware status does not identify upper versus lower threshold crossing. Event enable writes update the cached alarm mask under the XADC mutex and delegate hardware masking to `xadc->ops->update_alarm()`. Event value writes update either temperature hysteresis or one threshold register under the mutex.

## Dependencies

The file depends on IIO event APIs, `xilinx-xadc.h` for `struct xadc`, alarm bits, threshold register constants, and locked ADC register accessors provided by the core.

## Integration Points

The callbacks are referenced by `xadc_info` in `xilinx-xadc-core.c`, while hardware interrupt paths call `xadc_handle_events()`. Userspace interacts through per-channel IIO event attributes for threshold enable, threshold value, and temperature hysteresis.

## Risks

Event-to-channel lookup assumes every alarm bit maps to an exposed channel and returns a channel pointer after linear search. Voltage event direction is intentionally imprecise. The cached `xadc->threshold[]` array must remain synchronized with hardware writes, and event writes require the XADC mutex to satisfy register-access locking.

## Test/Build Signals

Build signal is successful linkage with the core driver declarations in `xilinx-xadc.h`. Runtime signals include correct event sysfs files, alarm enable toggling, threshold register updates, hysteresis handling for temperature, and IIO event delivery from both Zynq and AXI interrupt handlers.
