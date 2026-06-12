# Research: sources/linux/drivers/media/pci/cx88/Makefile

## Purpose

This Makefile maps cx88 Kconfig symbols to kernel object modules. It defines the common cx88 core object composition, the analog video and MPEG transport helper objects, optional ALSA/Blackbird/DVB modules, and include paths for tuner and DVB frontend headers.

## Important APIs/Data Structures

- `cx88xx-objs` builds the shared core module from `cx88-cards.o`, `cx88-core.o`, `cx88-i2c.o`, `cx88-tvaudio.o`, `cx88-dsp.o`, and `cx88-input.o`.
- `cx8800-objs` builds the analog video/VBI module from `cx88-video.o` and `cx88-vbi.o`.
- `cx8802-objs` builds the shared MPEG transport module from `cx88-mpeg.o`.
- `obj-$(CONFIG_...)` lines attach modules to `VIDEO_CX88`, `VIDEO_CX88_MPEG`, `VIDEO_CX88_ALSA`, `VIDEO_CX88_BLACKBIRD`, `VIDEO_CX88_DVB`, and `VIDEO_CX88_VP3054`.
- `ccflags-y` adds local include search paths for `drivers/media/tuners` and `drivers/media/dvb-frontends`.

## Control Flow

- When `CONFIG_VIDEO_CX88` is enabled, the build emits `cx88xx.o` and `cx8800.o`.
- When `CONFIG_VIDEO_CX88_MPEG` is enabled, the build emits `cx8802.o`, which is shared by DVB and Blackbird MPEG encoder support.
- Optional feature symbols independently add `cx88-alsa.o`, `cx88-blackbird.o`, `cx88-dvb.o`, and `cx88-vp3054-i2c.o`.
- The compiler include paths are applied to all objects in this directory so source files can include tuner and frontend headers by basename.

## Dependencies

- The Makefile depends on the Kconfig symbols defined in the neighboring `Kconfig`.
- It relies on the kernel kbuild object aggregation convention where `<module>-objs` lists are linked into the module named by `obj-y` or `obj-m`.
- The include flags support direct inclusion of headers such as `dvb-pll.h`, `mt352.h`, `zl10353.h`, and tuner headers used by `cx88-dvb.c`.

## Integration Points

- `cx88xx` is the shared provider for board tables, core register/DMA helpers, I2C, TV audio, DSP detection, and input handling.
- `cx8800` provides analog video and VBI nodes on top of the shared core.
- `cx8802` is the common transport engine that optional `cx88-dvb` and `cx88-blackbird` mini-drivers acquire through the cx8802 driver framework.
- Build-time object separation mirrors PCI function separation: base video, audio DMA, MPEG transport, and board-specific frontend support are modular.

## Risks

- Removing `cx88-dsp.o` from `cx88xx-objs` would break stereo/SAP detection users while leaving source files present.
- Optional modules rely on shared symbols exported by `cx88xx` and cx8802 support; a configuration that omits the right object can produce link or runtime module-load failures.
- Header include paths are broad and order-sensitive. Moving frontend or tuner headers without updating `ccflags-y` would break DVB compilation.
- Since `cx8802.o` is hidden behind `CONFIG_VIDEO_CX88_MPEG`, dependency mistakes in Kconfig can stop both DVB and Blackbird from building.

## Test/Build Signals

- Build signal: `make M=drivers/media/pci/cx88` with the relevant config symbols should produce the expected module set.
- Link signal: optional module builds validate that `cx88xx` and `cx8802` export the symbols used by ALSA, DVB, and Blackbird code.
- Configuration signal: toggling ALSA, DVB, Blackbird, and VP3054 symbols should only affect their corresponding objects plus the shared MPEG object when needed.
- Include signal: successful compilation of `cx88-dvb.c` verifies that tuner and DVB frontend include paths are correct.
