# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/Makefile

## Purpose
This Makefile builds the BCM2835 MMAL VCHIQ service object.

## Important APIs/Data Structures
- `bcm2835-mmal-vchiq-objs := mmal-vchiq.o` defines the composite object contents.
- `obj-$(CONFIG_BCM2835_VCHIQ_MMAL) += bcm2835-mmal-vchiq.o` enables the object from Kconfig.

## Control Flow
Kbuild links `mmal-vchiq.o` into `bcm2835-mmal-vchiq.o` when the MMAL VCHIQ symbol is enabled.

## Dependencies
The Makefile depends on `CONFIG_BCM2835_VCHIQ_MMAL` and the sibling source file `mmal-vchiq.c`, plus headers in this directory.

## Integration Points
The parent Raspberry Pi Makefile descends into this directory when MMAL support is enabled. The resulting object links MMAL service code against the VCHIQ interfaces built by the parent driver.

## Risks
The composite contains one implementation object, so any additional MMAL sources require Makefile updates. Header-only files in this work item do not build independently; they are consumed by `mmal-vchiq.o`.

## Test/Build Signals
Build signals are generation of `bcm2835-mmal-vchiq.o` and successful dependency resolution against VCHIQ core symbols and MMAL headers.
