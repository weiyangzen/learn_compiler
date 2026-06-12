# Research: sources/linux/drivers/input/mouse/appletouch.c

## Purpose
`appletouch.c` drives older Apple PowerBook and MacBook USB touchpads that expose raw sensor arrays after a device-specific mode switch. It converts sensor intensity changes into absolute pointer coordinates, pressure, finger-count tool events, and button state.

## Important APIs/Data Structures
- `struct atp_info` describes model-specific packet size, sensor counts, scaling, fuzz, and the completion callback.
- USB device IDs in `atp_table` map Apple product IDs to `fountain_info` or `geyser*` descriptors.
- `struct atp` stores USB/input objects, raw data buffers, sensor history, accumulators, smoothing buffers, and reinit work.
- `atp_complete_geyser_1_2()` and `atp_complete_geyser_3_4()` are URB completion callbacks and packet decoders.
- `atp_geyser_init()` switches newer devices from HID mouse packets to raw sensor reports.

## Control Flow
Probe finds an interrupt-in endpoint, allocates `struct atp`, an input device, an URB, and coherent data buffer, optionally switches Geyser devices into raw mode, sets ABS/key capabilities, registers the input device, and stores driver data on the USB interface. Opening submits the URB. Completion callbacks validate URB status, reorder raw X/Y sensor bytes for the hardware generation, update baseline or accumulated deltas, calculate absolute position and finger count, smooth motion, report `BTN_TOUCH`, `ABS_X`, `ABS_Y`, `ABS_PRESSURE`, `BTN_TOOL_*`, and `BTN_LEFT`, then resubmit the URB. Geyser 3/4 idle traffic schedules reinitialization work instead of endlessly resubmitting.

## Dependencies
The driver depends on the USB core, input subsystem, coherent DMA buffers for interrupt transfers, workqueues, and Apple-specific USB control-message mode switching. It is built by `CONFIG_MOUSE_APPLETOUCH`.

## Integration Points
The USB driver table binds Apple touchpad product IDs. The input device provides absolute single-pointer style events with finger-count tool bits. Suspend/resume kills and resubmits the URB, while reset-resume reruns the raw-mode switch through `atp_recover()`.

## Risks
Sensor ordering differs between generations, and bad indexing corrupts coordinates. Baseline and accumulator logic can drift or lose touch release events. Raw-mode switching is required for most devices and can fail after reset or resume. Completion callbacks must avoid resubmitting on fatal URB statuses and must coordinate with reinit work on close/disconnect.

## Test/Build Signals
Build signal is successful `CONFIG_MOUSE_APPLETOUCH` compilation. Runtime signals include USB match on listed Apple IDs, successful Geyser mode initialization, continuous URB completion without malformed packet spam, correct absolute motion, pressure and finger count events, and working suspend/resume/reset-resume recovery.
