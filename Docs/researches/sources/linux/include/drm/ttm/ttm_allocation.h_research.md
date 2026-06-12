# Research: sources/linux/include/drm/ttm/ttm_allocation.h

## Purpose
Defines allocation policy flags shared by TTM page pools and resource-allocation paths.

## Important APIs/Data Structures
Macros encode the beneficial high-order pool limit, use of coherent DMA allocation, DMA32 allocation, and propagation of `-ENOSPC` from resource managers rather than converting it to `-ENOMEM`.

## Control Flow
There is no control flow. Callers OR these flags into pool/device allocation configuration and allocation paths branch on them later.

## Dependencies
Depends on `BIT()` availability from including context.

## Integration Points
Integrates TTM pool setup with driver preferences for DMA addressing, coherent memory, and error semantics.

## Risks
Flags share one integer namespace; mixing unsupported bits or misinterpreting the low byte order field can change allocation behavior.

## Test/Build Signals
Build signals are macro visibility. Runtime signals include expected page allocation source, DMA addressability, and preserved `-ENOSPC` errors when requested.
