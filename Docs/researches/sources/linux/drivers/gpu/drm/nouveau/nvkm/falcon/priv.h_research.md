# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/falcon/priv.h

## Purpose
- Collects private Falcon register helper prototypes and shared low-level function declarations used by chip-specific Falcon implementations.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- This file contributes declarations or build metadata rather than standalone callable APIs.

## Control Flow
- This header has no standalone runtime flow; it shapes compilation by declaring state, callback tables, and helper prototypes used by companion C files.
- Control passes through whichever implementation installs the declared callbacks or includes the declared data.

## Dependencies
- Includes `core/falcon.h`.
- Relies on NVKM core/device/subdev helpers, firmware blobs, and Falcon register/queue abstractions visible through the included headers.

## Integration Points
- Shared by SEC2, ACR high-secure firmware loading, and other falcon-backed engines that need memory transfer, reset, firmware boot, or queue services.
- The callback tables in chip files are installed into engine/subdev-specific Falcon instances.

## Risks
- PIO/DMA transfers require exact alignment, register sequencing, and timeout handling; silent truncation can leave firmware partially loaded.
- Queue sequence ownership is concurrency-sensitive because callbacks, waits, and interrupts share the same ring state.

## Test/Build Signals
- Build coverage should include at least one falcon-backed engine so shared helper symbols are referenced.
- Runtime signals include firmware memory transfer traces, queue command completion, message callbacks, reset/boot polling, and timeout diagnostics.
