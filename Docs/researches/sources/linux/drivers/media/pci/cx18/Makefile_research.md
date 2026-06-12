# Research: sources/linux/drivers/media/pci/cx18/Makefile

## Purpose
Defines the cx18 main driver and cx18 ALSA module object composition for Kbuild.

## Important APIs/Data Structures
`cx18-objs` lists the main driver units, including driver, cards, I2C, firmware, GPIO, queues, streams, file ops, ioctls, controls, mailbox, VBI, audio, video, IRQ, A/V core/audio/firmware/VBI, SCB, DVB, and I/O. `cx18-alsa-objs` links `cx18-alsa-main.o` and `cx18-alsa-pcm.o`. Additional include paths point to DVB frontend and tuner headers.

## Control Flow
No runtime flow exists. Kbuild links object lists into `cx18.o` and `cx18-alsa.o` based on Kconfig.

## Dependencies
Depends on all listed local source files and on external frontend/tuner include paths for selected code.

## Integration Points
Integrates the source subset into the kernel media PCI build. The ALSA object list produces a separate module that hooks into the main cx18 driver at runtime through `cx18_ext_init`.

## Risks
Missing an object from `cx18-objs` can cause unresolved symbols for cross-file helpers such as `cx18_av_*` or stream functions. Include paths must remain valid relative to the kernel tree.

## Test/Build Signals
Successful builds of both `cx18.o` and `cx18-alsa.o` validate the object lists. Link errors are the main signal for dependency drift.
