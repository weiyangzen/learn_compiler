# Research: sources/linux/drivers/media/pci/saa7134/Makefile

## Purpose
This Makefile defines the object composition for the SAA7134 driver family and the include paths needed for tuner, DVB frontend, and GO7007 integration.

## Important APIs/Data Structures
- `saa7134-y` builds the base composite module from cards, core, I2C, TS, TV audio, VBI, and video objects.
- `saa7134-$(CONFIG_VIDEO_SAA7134_RC)` conditionally adds remote input support.
- `obj-$(CONFIG_VIDEO_SAA7134)` builds `saa7134.o` and `saa7134-empress.o`.
- Optional object rules build `saa7134-go7007.o`, `saa7134-alsa.o`, and `saa7134-dvb.o`.
- `ccflags-y` adds tuner, DVB frontend, and GO7007 include directories.

## Control Flow
There is no runtime control flow. Kbuild uses enabled Kconfig symbols to decide which SAA7134 objects and feature modules are compiled.

## Dependencies
The object rules depend on the Kconfig symbols defined in the adjacent Kconfig file. Include paths match direct includes in the broader SAA7134 source set for media tuner, DVB frontend, and USB GO7007 headers.

## Integration Points
The base composite object shares common card/core/I2C/video/audio/VBI/TS code, while feature modules layer on MPEG encoder, ALSA, and DVB behavior. The RC object is linked into the base module only when enabled.

## Risks
The base `VIDEO_SAA7134` target always adds `saa7134-empress.o`, so Kconfig and source-level guards must keep unsupported encoder paths safe. Missing feature object rules or include flags would cause runtime feature absence or build failures.

## Test/Build Signals
Successful builds should create the base module and only the enabled optional modules. Link failures around `saa7134-input`, DVB frontend, ALSA, or GO7007 symbols indicate Makefile/Kconfig mismatch.
