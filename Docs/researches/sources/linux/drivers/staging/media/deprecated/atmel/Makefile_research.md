# Research: sources/linux/drivers/staging/media/deprecated/atmel/Makefile

## Purpose
This Makefile maps the deprecated Atmel/Microchip ISC Kconfig symbols to the staging media object files.

## Important APIs/data structures
- `atmel-isc-objs = atmel-sama5d2-isc.o` builds the SAMA5D2 platform module.
- `atmel-xisc-objs = atmel-sama7g5-isc.o` builds the SAMA7G5 platform module.
- `atmel-isc-common-objs = atmel-isc-base.o atmel-isc-clk.o` builds the shared base and clock support.
- `obj-$(CONFIG_VIDEO_ATMEL_ISC_BASE)`, `obj-$(CONFIG_VIDEO_ATMEL_ISC)`, and `obj-$(CONFIG_VIDEO_ATMEL_XISC)` hook the objects into kbuild.

## Control flow
kbuild expands selected config symbols into module or built-in object targets. The platform-specific objects link against the common module symbols exported by `atmel-isc-base.c` and `atmel-isc-clk.c`.

## Dependencies
It depends on the Kconfig fragment selecting `VIDEO_ATMEL_ISC_BASE` whenever either platform driver is built. The object names correspond directly to files in the same directory.

## Integration points
This file is the build bridge between the deprecated Atmel media Kconfig options and the actual common/platform driver implementations.

## Risks
If platform objects are selected without the base object, exported common symbols such as `atmel_isc_interrupt`, `atmel_isc_pipeline_init`, or `atmel_isc_clk_init` would be missing. Any file rename must update this Makefile and Kconfig together.

## Test/build signals
`make M=drivers/staging/media/deprecated/atmel` or broader kernel builds should produce the selected modules. Link success confirms the common object is included with each platform driver.
