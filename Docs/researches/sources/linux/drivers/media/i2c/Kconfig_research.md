# Research: sources/linux/drivers/media/i2c/Kconfig

## Purpose
Defines configuration options for a broad set of media I2C subdevice drivers. For this work item, the relevant entries are AD5820 lens, ADP1653 flash, and ADV7170/ADV7175 video encoders.

## Important APIs/Data Structures
- `VIDEO_CAMERA_LENS` menu gates lens drivers and depends on camera support plus I2C.
- `VIDEO_AD5820` is a tristate AD5820 lens voice-coil option depending on `GPIOLIB`.
- `VIDEO_ADP1653` is a tristate flash controller option depending on `I2C && VIDEO_DEV`, selecting `MEDIA_CONTROLLER` and `V4L2_ASYNC`.
- `VIDEO_ADV7170` and `VIDEO_ADV7175` are tristate video encoder options depending on `VIDEO_DEV && I2C`.

## Control Flow
Kconfig visibility is organized by media category: lens devices under `VIDEO_CAMERA_LENS`, flash devices under a flash menu, and video encoders under an ancillary subdevice menu. Selecting the symbols controls Makefile object inclusion.

## Dependencies
Depends on broader media support symbols, I2C, V4L2 video device support, GPIOLIB for AD5820, and selected media-controller/asynchronous subdevice infrastructure for ADP1653.

## Integration Points
The symbols connect directly to `drivers/media/i2c/Makefile` object lines for `ad5820.o`, `adp1653.o`, `adv7170.o`, and `adv7175.o`.

## Risks
The file contains many unrelated drivers; changes near these symbols can affect menu visibility or selected support libraries. ADP1653 selects async/controller support while AD5820 relies on surrounding lens menu selections.

## Test/Build Signals
Build coverage should toggle each of `CONFIG_VIDEO_AD5820`, `CONFIG_VIDEO_ADP1653`, `CONFIG_VIDEO_ADV7170`, and `CONFIG_VIDEO_ADV7175` as built-in and module where possible, confirming dependency prompts and object inclusion.
