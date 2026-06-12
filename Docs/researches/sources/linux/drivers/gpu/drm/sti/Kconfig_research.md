# Research: sources/linux/drivers/gpu/drm/sti/Kconfig

## Purpose
Defines the DRM option for STMicroelectronics stiH4xx SoC display support.

## Important APIs/data structures
The single `DRM_STI` symbol selects reset controller, DRM client selection, KMS helpers, GEM DMA helpers, DRM panel support, firmware loader, and optionally HDMI codec support when ASoC is enabled.

## Control flow
When enabled for `ARCH_STI` or compile testing, Kbuild builds the composite `sti-drm` driver listed in the local Makefile.

## Dependencies
Requires OF, DRM, and either STi architecture or `COMPILE_TEST`.

## Integration points
Controls compilation of the broader STi display driver stack, including the AWG utility files in this work item.

## Risks
This is a broad SoC display stack option; enabling it pulls many subcomponents. Hardware behavior also depends on firmware availability and DT topology outside this file.

## Test/build signals
Build validation is successful compilation of `sti-drm.o` with all selected helper dependencies.
