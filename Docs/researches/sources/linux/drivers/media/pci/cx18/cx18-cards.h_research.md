# Research: sources/linux/drivers/media/pci/cx18/cx18-cards.h

## Purpose
This header defines the schema and constants used to describe CX23418 board variants. It is the shared contract between the static card database and driver subsystems that initialize hardware, enumerate inputs, and register subdevices.

## Important APIs/Data Structures
Hardware flags such as `CX18_HW_TUNER`, `CX18_HW_DVB`, and `CX18_HW_GPIO_RESET_CTRL` identify board components. Input constants describe video and audio connector types. `struct cx18_card` aggregates V4L2 capabilities, hardware masks, video/audio/radio inputs, GPIO init/reset/audio mux data, tuner entries, I2C address lists, DDR parameters, and PCI ID lists. Public helpers are `cx18_get_card()`, `cx18_get_input()`, and `cx18_get_audio_input()`.

## Control Flow
The header has no runtime flow. Its constants shape probe-time detection and initialization: selected `struct cx18_card` data is copied into `struct cx18` fields and then consumed by GPIO, I2C, firmware memory setup, ioctl enumeration, and DVB registration.

## Dependencies
It relies on V4L2 types such as `v4l2_std_id`, `struct v4l2_input`, and `struct v4l2_audio`, which are available through including contexts such as `cx18-driver.h`.

## Integration Points
`cx18-cards.c` defines the records. `cx18-driver.c` selects records. `cx18-firmware.c` reads DDR settings. `cx18-gpio.c` reads GPIO settings. `cx18-i2c.c` reads I2C address lists. `cx18-ioctl.c` and `cx18-video/audio` paths use the input maps.

## Risks
The ordering of hardware flags must stay aligned with arrays in `cx18-i2c.c`. The fixed maximum counts bound table sizes; adding inputs or tuners requires coordinated changes. Board data errors propagate across many subsystems.

## Test/Build Signals
Build errors usually indicate struct layout or type mismatches. Runtime signals include correct component probing from `hw_all`, correct input counts, and no invalid index errors when enumerating all listed inputs.
