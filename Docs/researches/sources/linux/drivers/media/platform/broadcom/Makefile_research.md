# Research: sources/linux/drivers/media/platform/broadcom/Makefile

## Purpose
This Makefile builds the Broadcom Unicam driver object when its Kconfig symbol is enabled.

## Important APIs/data structures
The only build rule is `obj-$(CONFIG_VIDEO_BCM2835_UNICAM) += bcm2835-unicam.o`. The file uses kbuild object selection and defines no runtime structures.

## Control flow
During kernel build, the value of `CONFIG_VIDEO_BCM2835_UNICAM` determines whether `bcm2835-unicam.c` is omitted, compiled into built-in objects, or built as a loadable module.

## Dependencies
The Makefile depends on the Kconfig symbol from the same directory. Compilation of `bcm2835-unicam.o` also consumes `bcm2835-unicam-regs.h`.

## Integration points
This is the build connection between the Broadcom media platform directory and the Unicam source file.

## Risks
The rule assumes the driver remains a single translation unit plus header. Additional helper objects would require a composite object rule.

## Test/build signals
`CONFIG_VIDEO_BCM2835_UNICAM=m` should produce `bcm2835-unicam.ko`; `y` should link the object into the media platform built-in set.
