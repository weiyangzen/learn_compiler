# Research: sources/linux/drivers/block/zram/backend_deflate.h

## Purpose
This header exposes the deflate backend's exported `zcomp_ops` object to the zram compression dispatcher.

## Important APIs/Data Structures
- Includes `zcomp.h` for `struct zcomp_ops`.
- Declares `extern const struct zcomp_ops backend_deflate;`.

## Control Flow
There is no runtime flow. The header exists so compile-time users can refer to the deflate backend by symbol.

## Dependencies
- `zcomp.h` supplies the shared backend interface.

## Integration Points
- `zcomp.c` includes this header and, when configured, inserts `backend_deflate` into the `backends[]` registry.

## Risks
- Incorrect declaration would surface as a build or link failure rather than a runtime issue.

## Test/Build Signals
- The build signal is successful resolution of `backend_deflate`.
- Runtime visibility is indirect: the compressor name only appears if the object is linked and registered.
