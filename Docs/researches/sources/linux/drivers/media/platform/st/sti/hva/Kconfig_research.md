# Research: sources/linux/drivers/media/platform/st/sti/hva/Kconfig

## Purpose
This Kconfig file declares the ST HVA V4L2 encoder driver and optional debugfs support.

## Important APIs/data structures
The symbols are `VIDEO_STI_HVA` and `VIDEO_STI_HVA_DEBUGFS`. The main driver is tristate, depends on V4L2 mem2mem, `VIDEO_DEV`, and `ARCH_STI || COMPILE_TEST`, and selects `VIDEOBUF2_DMA_CONTIG` plus `V4L2_MEM2MEM_DEV`. Debugfs support is a bool depending on the driver and `DEBUG_FS`.

## Control flow
Configuration flow is direct: enabling `VIDEO_STI_HVA` builds the `st-hva` module; enabling debugfs additionally includes the debugfs object through the Makefile.

## Dependencies
This file depends on kernel media Kconfig symbols and the debugfs Kconfig option. Its selected symbols match vb2/mem2mem APIs used by the encoder implementation.

## Integration points
The symbols control `hva/Makefile`, conditional compilation in debug code, and the user-visible module name documented as `st-hva`.

## Risks
If the driver gains additional backend dependencies, they must be expressed here or compile/runtime failures may appear under `COMPILE_TEST`. Debugfs is optional and should not be required for core encoding.

## Test/build signals
Expected signals are successful `st-hva` builds with and without `VIDEO_STI_HVA_DEBUGFS`, including `COMPILE_TEST` configurations.
