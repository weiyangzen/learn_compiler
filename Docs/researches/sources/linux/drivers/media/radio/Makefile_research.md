# Research: sources/linux/drivers/media/radio/Makefile

## Purpose
This Makefile maps radio Kconfig symbols to kernel objects and subdirectories.

## Important APIs/data structures
Important build entries include `obj-$(CONFIG_USB_DSBR) += dsbr100.o`, `obj-$(CONFIG_USB_KEENE) += radio-keene.o`, `obj-$(CONFIG_USB_MA901) += radio-ma901.o`, `obj-$(CONFIG_RADIO_MAXIRADIO) += radio-maxiradio.o`, and ISA-related objects such as `radio-aimslab.o`, `radio-aztech.o`, `radio-cadet.o`, `radio-gemtek.o`, and `radio-isa.o`. `shark2-objs` is a multi-object module outside the listed source set.

## Control flow
No runtime control flow exists. Kbuild includes objects based on `CONFIG_*` values and descends into selected subdirectories.

## Dependencies
The Makefile depends on symbols declared in the radio Kconfig hierarchy and on local source object names matching the C files.

## Integration points
It integrates with the kernel build system and is the build counterpart to module registration in each driver source.

## Risks
The comment asks to keep entries alphabetically sorted by Kconfig name; adding objects out of order increases maintenance friction. Missing helper objects, such as `radio-isa.o` for ISA board drivers, would break link-time symbol resolution.

## Test/build signals
Successful `M=drivers/media/radio` style builds or full kernel builds with each selected config validate this mapping. Link errors identify stale object names or missing helper selections.
