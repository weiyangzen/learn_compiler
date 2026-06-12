# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_sp.h

## Purpose
This header declares the host interface for configuring and controlling AtomISP SP-side CSS execution.

## Important APIs/Data Structures
It exposes pipeline lifecycle functions, stage/group storage, binary-copy helpers, host2sp command helpers, frame and metadata update functions, event IRQ mask initialization, SP start/running-state controls, input circuit programming, sync generator and PRBS configuration, raw-pool locking, event queue enablement, continuous-viewfinder control, global reset, and DMA debug mask APIs. It also declares global SP staging structures.

## Control Flow
Callers use this interface by building a CSS pipeline, calling `sh_css_sp_init_pipeline()`, storing stage/group data, updating host2sp frame pools as buffers change, starting the SP through `sh_css_sp_start_isp()`, and then using command/IRQ APIs for runtime coordination.

## Dependencies
The header depends on system-wide AtomISP IDs, type support, input formatter configuration, CSS binary descriptions, CSS public types, and pipeline objects.

## Integration Points
This is the main declaration point between CSS stream/pipe setup code and `sh_css_sp.c`. It also exposes firmware-facing globals used by debug and parameter-transfer paths.

## Risks
The interface exposes mutable globals and many low-level knobs, so call ordering matters. Host2sp commands require the SP to be ready for a new command. Several APIs accept raw indexes, pipe numbers, and frame numbers that must match firmware limits.

## Test and Build Signals
Build signals include all users compiling against the declared prototypes and enum types. Runtime signals include SP start/stop state matching hardware state, successful command handoff, and correct buffer metadata reaching firmware.
