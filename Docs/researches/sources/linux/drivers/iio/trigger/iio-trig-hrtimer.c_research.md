# Research: sources/linux/drivers/iio/trigger/iio-trig-hrtimer.c

## Purpose
This file implements an IIO software trigger type named `hrtimer`, producing periodic trigger polls using a high-resolution timer with configurable sampling frequency.

## Important APIs/Data Structures
- `struct iio_hrtimer_info` embeds `struct iio_sw_trigger`, an `hrtimer`, sampling-frequency fields, and computed period.
- `sampling_frequency` device attribute uses `iio_str_to_fixpoint()` and `iio_format_value()`.
- `iio_hrtimer_trig_handler()` forwards the timer and calls `iio_trigger_poll()`.
- `iio_hrtimer_trigger_ops.set_trigger_state` starts or cancels the hrtimer.
- `module_iio_sw_trigger_driver()` registers the software trigger type.

## Control Flow
Creating the trigger allocates private state and an IIO trigger, installs ops and attributes, initializes the hrtimer, sets a default 100 Hz period, registers the trigger, and initializes the configfs software-trigger group. Enabling the trigger starts the hrtimer in hard relative mode; each timer callback re-arms itself and polls consumers. Disabling cancels the timer. Removal unregisters first, then cancels the timer and frees state.

## Dependencies
The driver depends on hrtimer APIs, IIO trigger core, IIO software trigger support, configfs item typing, and IIO string/format helpers. It is selected by `CONFIG_IIO_HRTIMER_TRIGGER`.

## Integration Points
Users create this software trigger through the IIO software trigger/configfs path and configure `sampling_frequency` through sysfs. IIO devices can bind to the resulting trigger for periodic buffered sampling.

## Risks
Very high requested rates can create heavy interrupt-context load. Frequency parsing stores integer Hz and micro-Hz but computes period from milli-Hz, so rounding behavior matters. Removal must keep the unregister-before-cancel ordering to avoid rearming races.

## Test/Build Signals
Build with `IIO_SW_TRIGGER`. Runtime tests should create an hrtimer trigger, read/write sampling frequency, enable a buffered IIO device against it, verify periodic samples, and remove it while active.
