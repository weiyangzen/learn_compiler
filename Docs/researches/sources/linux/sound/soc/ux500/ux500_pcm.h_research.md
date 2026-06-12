# Research: sources/linux/sound/soc/ux500/ux500_pcm.h

## Purpose

`ux500_pcm.h` declares the registration interface for the Ux500 dmaengine PCM platform wrapper. It allows the MSP DAI platform driver to install and remove PCM support without exposing implementation details.

## Important APIs/Data Structures

- `ux500_pcm_register_platform(struct platform_device *pdev)` registers the dmaengine PCM platform for a Ux500 MSP platform device.
- `ux500_pcm_unregister_platform(struct platform_device *pdev)` unregisters it.

## Control Flow

The header has no control flow. `ux500_msp_dai.c` calls the register helper after ASoC component registration and calls the unregister helper during remove.

## Dependencies

The header includes `<asm/page.h>` and `<linux/workqueue.h>`, though the declarations themselves only require `struct platform_device` from including contexts. The implementation depends on dmaengine PCM APIs.

## Integration Points

This is the local contract between `ux500_msp_dai.c` and `ux500_pcm.c`. It supports the build split where `ux500_pcm.o` is a separate platform-DMA composite object.

## Risks

The header does not include a direct forward declaration for `struct platform_device`, so including source files must already provide it through other headers. The register/unregister helpers are exported, which broadens potential callers beyond the local MSP driver.

## Test/Build Signals

Build validation includes successful compilation of `ux500_msp_dai.c` using these prototypes and exported symbol resolution from `ux500_pcm.c`. Runtime validation is covered by successful PCM platform registration/unregistration during MSP device probe/remove.
