# Research: sources/linux/drivers/media/pci/ivtv/Makefile

## Purpose
This Makefile defines the object composition for the ivtv main driver, ivtv ALSA capture module, and ivtv framebuffer module.

## Important APIs/Data Structures
`ivtv-objs` lists the main driver's routing, card, control, driver, file operation, firmware, GPIO, I2C, ioctl, IRQ, mailbox, queue, stream, UDMA, VBI, and YUV objects. `ivtv-alsa-objs` consists of `ivtv-alsa-main.o` and `ivtv-alsa-pcm.o`.

## Control Flow
Kbuild emits `ivtv.o` for `CONFIG_VIDEO_IVTV`, `ivtv-alsa.o` for `CONFIG_VIDEO_IVTV_ALSA`, and `ivtvfb.o` for `CONFIG_VIDEO_FB_IVTV`. Additional include paths are supplied for tuner and DVB frontend headers.

## Dependencies
The Makefile depends on Kconfig symbols from the same directory and source/header relationships in the ivtv driver family.

## Integration Points
The ALSA files in this work item are linked together only when `VIDEO_IVTV_ALSA` is enabled. The main driver must be present because the ALSA module uses ivtv stream and device state.

## Risks
Object list omissions cause link failures or missing driver behavior. Include path changes may break access to tuner/frontend headers used by the main driver sources.

## Test/Build Signals
Build signals include successful link of `ivtv.o`, `ivtv-alsa.o`, and `ivtvfb.o` under their respective config symbols. For this subset, `ivtv-alsa.o` should contain both ALSA main and PCM objects.
