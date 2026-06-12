# Research: sources/linux/drivers/gpu/drm/pl111/pl111_versatile.h

## Purpose
This header exposes the Versatile-family board initialization hook used by the generic PL111 driver.

## Important APIs/data structures
- `pl111_versatile_init(struct drm_device *dev, struct pl111_drm_dev_private *priv)` is the only public API.
- `struct pl111_drm_dev_private` is forward-declared.
- The header includes `pl111_drm.h`, which supplies the private data definition and related PL111 types.

## Control flow
There is no runtime control flow in the header. It provides a declaration so `pl111_drv.c` can call the board-detection and variant-selection code implemented in `pl111_versatile.c`.

## Dependencies
The header depends on `pl111_drm.h` and on `struct drm_device` being available through included headers. It also forward-declares `struct device`, although that type is not used by the declared function.

## Integration points
The generic AMBA probe path calls `pl111_versatile_init()` after MMIO mapping and before Nomadik setup, IRQ registration, and modeset setup.

## Risks
The `#include <linux/device.h>` and `#include "pl111_drm.h"` appear before the include guard, so repeated inclusion still repeats those includes. That is usually harmless but weaker than a conventional self-contained guard. The prototype couples the board helper directly to PL111 private state.

## Test/build signals
Successful PL111 builds verify the prototype matches `pl111_versatile.c`. Header hygiene can be checked by duplicate inclusion and by compiling with only the expected PL111 dependencies in scope.
