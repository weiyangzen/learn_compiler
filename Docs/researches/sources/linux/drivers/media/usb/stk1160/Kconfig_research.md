# Research: sources/linux/drivers/media/usb/stk1160/Kconfig

## Purpose
Kconfig entry for STK1160 USB analog video capture devices.

## Important APIs/Data Structures
- `config VIDEO_STK1160` controls the STK1160 driver.
- It is `tristate`, selects `VIDEOBUF2_VMALLOC`, and selects `VIDEO_SAA711X`.

## Control Flow
No runtime flow exists here. The configuration entry becomes available when V4L2 video-device support and I2C are enabled, then controls whether the local Makefile links the composite `stk1160.o` module.

## Dependencies
Depends on `VIDEO_DEV` and `I2C`. Selects the vb2 vmalloc allocator and SAA711x decoder support because the driver uses an I2C-attached SAA7113-compatible decoder.

## Integration Points
Feeds `CONFIG_VIDEO_STK1160` to Kbuild. The help text also documents that audio capture is handled by `snd-usb-audio`, not this driver, even though the source includes AC97 setup helpers.

## Risks
The selected SAA711x dependency is required for subdevice integration; dropping it would break decoder registration. The help text sets expectations around audio ownership, so changing driver behavior would need Kconfig/help updates.

## Test/Build Signals
`CONFIG_VIDEO_STK1160=m` should produce `stk1160.ko` and compile with SAA711x and vb2 vmalloc support present. Configurations lacking `I2C` should not expose the option.
