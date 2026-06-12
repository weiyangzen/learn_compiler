# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/Kbuild

## Purpose
This Kbuild fragment enumerates the NV50 display implementation objects that are linked into the nouveau driver. It defines which core, head, output, window, cursor, overlay, LUT, CRC, and immediate-channel implementations are built for NV50 and newer display classes.

## Important APIs/Data Structures
- `nouveau-y += ...` entries unconditionally include display core, LUT, base, cursor, output, head, window, and overlay objects.
- `nouveau-$(CONFIG_DEBUG_FS) += ...` conditionally includes CRC/debugfs support objects.
- The listed object files correspond to per-class implementations such as `core507d`, `corec37d`, `base907c`, `cursc37a`, and CRC variants.

## Control Flow
Kbuild has no runtime flow, but it determines which translation units are available to runtime class dispatch. The order groups related display features and class generations.

## Dependencies
It depends on the kernel build system and the `CONFIG_DEBUG_FS` option for CRC support. The object list must stay consistent with function declarations in headers such as `core.h`, `base.h`, `curs.h`, and `crc.h`.

## Integration Points
Runtime class selection in `nv50_core_new()`, `nv50_base_new()`, and `nv50_curs_new()` assumes the implementations named here are linked. Debugfs CRC hooks only become available when the CRC objects are built.

## Risks
Missing an object here can produce link failures or disable support for a display class even if the source file exists. Adding CRC files outside the debugfs guard would change build dependencies for non-debugfs configurations.

## Test/Build Signals
The main signal is successful nouveau module linkage across `CONFIG_DEBUG_FS=y` and disabled configurations. A secondary signal is that all class dispatch tables resolve their referenced constructor and function-table symbols.
