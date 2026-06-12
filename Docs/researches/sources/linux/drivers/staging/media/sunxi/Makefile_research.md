# Research: sources/linux/drivers/staging/media/sunxi/Makefile

## Purpose
This Makefile routes enabled Sunxi staging media drivers into their subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_VIDEO_SUNXI_CEDRUS) += cedrus/`
- `obj-$(CONFIG_VIDEO_SUN6I_ISP) += sun6i-isp/`

## Control Flow
Kbuild conditionally descends into `cedrus/` or `sun6i-isp/` depending on the corresponding Kconfig symbols.

## Dependencies
It depends on the child Makefiles to define actual module objects. The symbols are defined in the child Kconfig files sourced by `Kconfig`.

## Integration Points
This file connects the staging media build hierarchy to the driver-local object composition for Cedrus and Sun6i ISP.

## Risks
Symbol/name mismatches would silently skip object builds. Since both entries are directory descents, child Makefile errors surface only when the matching symbol is enabled.

## Test/Build Signals
`make M=drivers/staging/media/sunxi` or an equivalent kernel build with either config enabled should descend into the selected subdirectory and produce the expected module object.
