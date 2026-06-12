# Research: sources/linux/drivers/media/radio/si470x/Kconfig

## Purpose
This Kconfig file defines the selectable build options for Silicon Labs Si470x FM radio support, split into a common core and USB/I2C transport drivers.

## Important APIs/Data Structures
- `config RADIO_SI470X` enables the common Si470x support and depends on `VIDEO_DEV`.
- `config USB_SI470X` enables the USB transport and depends on `USB && RADIO_SI470X`.
- `config I2C_SI470X` enables the I2C transport and depends on `I2C && RADIO_SI470X`.
- Help text documents known USB IDs, ALSA USB audio expectations, and the module names for each option.

## Control Flow
There is no runtime control flow. Build-time selection flows from `RADIO_SI470X` to either or both transport modules. The USB and I2C options cannot be selected unless the common driver is selected.

## Dependencies
The common option depends on the V4L2 video device core. USB support depends on the USB subsystem, and I2C support depends on the I2C subsystem.

## Integration Points
This file controls whether `radio-si470x-common.o`, `radio-si470x-usb.o`, and `radio-si470x-i2c.o` are available to the Makefile. The USB help text also points users toward `SND_USB_AUDIO` for audio capture because the radio driver handles control/RDS rather than audio playback.

## Risks
Selecting the common driver alone builds shared code without a bus transport. Users may also miss the ALSA USB audio dependency for audible USB radio playback because it is recommended but not enforced.

## Test/Build Signals
Build matrix signals include common-only, USB, I2C, and USB+I2C configurations. Menuconfig should enforce dependencies and produce the documented module names `radio-si470x-common`, `radio-usb-si470x`, and `radio-i2c-si470x`.
