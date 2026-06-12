# Research: sources/linux/drivers/media/radio/si470x/radio-si470x.h

## Purpose
This header defines the common register map, bit masks, private state, and exported common helpers for Silicon Labs Si470x FM radio receiver drivers. It is shared by bus-specific Si470x implementations so the USB and I2C front ends can use the same V4L2-facing device model and register definitions.

## Important APIs/Data Structures
`struct si470x_device` is the central state object. It embeds `v4l2_device`, `video_device`, a V4L2 control handler, cached 16-bit hardware registers, RDS buffering state, wait/completion primitives, and bus callback hooks for register get/set and file/querycap operations. Conditional fields add USB endpoint/URB buffers under `CONFIG_USB_SI470X` and I2C client/reset GPIO state under `CONFIG_I2C_SI470X`. Register constants cover `DEVICEID` through `RDSD`, including power, tuning, system configuration, status, and RDS fields.

## Control Flow
The header itself has no executable flow, but it defines the expected common path: bus code fills `si470x_device`, supplies `get_register`/`set_register`, and common routines such as `si470x_start`, `si470x_stop`, and `si470x_set_freq` operate on the cached register map. RDS data is delivered through the ring buffer and `read_queue`.

## Dependencies
It depends on Linux kernel core headers, input, V4L2 device/ioctl/control/event APIs, mutexes, completions, and optional USB/I2C support.

## Integration Points
The exported `si470x_viddev_template`, `si470x_ctrl_ops`, and common helper prototypes integrate with bus drivers and the V4L2 radio node. `FREQ_MUL` documents the V4L2 low-frequency unit conversion.

## Risks
Register bit definitions are hardware contract points; incorrect masks can break tuning, mute, seek, RDS, or GPIO interrupt behavior. The mixed common and bus-specific state increases sensitivity to configuration guards.

## Test/Build Signals
Build coverage comes through USB/I2C Si470x configs. Runtime signals include successful V4L2 radio registration, frequency changes, seek completion, and RDS read behavior.
