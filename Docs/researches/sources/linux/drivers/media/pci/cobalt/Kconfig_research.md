# Research: sources/linux/drivers/media/pci/cobalt/Kconfig

## Purpose
Declares the `VIDEO_COBALT` kernel configuration option for the Cisco Cobalt PCIe V4L2 driver and defines the subsystem dependencies and selected helper drivers needed to build it.

## Important APIs/Data Structures
The key item is `config VIDEO_COBALT`, a tristate option. It depends on video, I2C, MSI-capable PCI, MTD mapping support, GPIO or compile-test support, ALSA, and MTD. It selects media controller, V4L2 subdev API, I2C algorithm support, ALSA PCM, ADV7604/ADV7511/ADV7842 subdevices, and videobuf2 DMA-SG support.

## Control Flow
There is no runtime control flow. Build-time selection of this option controls whether `cobalt.o` is compiled and whether the selected helper components are enabled.

## Dependencies
The dependency list matches the implementation: PCI MSI for interrupts, MTD for flash probing, SND/SND_PCM for ALSA nodes, I2C and ADV subdevice drivers for HDMI receiver/transmitter control, and VB2 DMA-SG for buffer handling.

## Integration Points
Integrates the Cobalt driver into the media PCI Kconfig tree and pulls in the frameworks used by `cobalt-driver.c`, `cobalt-v4l2.c`, `cobalt-i2c.c`, `cobalt-flash.c`, and the ALSA files.

## Risks
The `DRM_I2C_ADV7511=n` condition avoids a conflicting ADV7511 provider, so configuration combinations can disable this driver unexpectedly. Because `VIDEO_COBALT` depends on `SND`, a video-only build cannot include the driver even if ALSA functionality is not wanted.

## Test/Build Signals
Build signals are `CONFIG_VIDEO_COBALT=m` or `y` causing `cobalt.o` to compile and link. Kconfig dependency testing should cover normal builds, `COMPILE_TEST`, and configurations with DRM ADV7511 enabled.
