# Research: sources/linux/drivers/block/zram/Makefile

## Purpose
This Makefile defines the zram module composition. It always builds the zram core from `zcomp.o` and `zram_drv.o`, then conditionally appends backend objects based on `CONFIG_ZRAM_BACKEND_*` symbols.

## Important APIs/Data Structures
- Core object list: `zram-y := zcomp.o zram_drv.o`
- Conditional backend object expansions keyed by `CONFIG_ZRAM_BACKEND_LZO`, `LZ4`, `LZ4HC`, `ZSTD`, `DEFLATE`, and `842`
- Final module target: `obj-$(CONFIG_ZRAM) += zram.o`

## Control Flow
- Kbuild evaluates `CONFIG_ZRAM`; if enabled, it links `zram.o`.
- The `zram-y` list is seeded with the mandatory frontend/compression-dispatch code.
- Conditional `zram-$(CONFIG_...) += ...` lines append the selected backend implementations to the final linked object.

## Dependencies
- Depends on Kbuild and the Kconfig symbols defined in `Kconfig`.
- Assumes `zcomp.c` can reference only the backend objects compiled in through these selections.

## Integration Points
- Directly couples Kconfig backend symbols to the concrete `.o` files present in the module.
- The object list determines which `backend_*` definitions satisfy the backend array in `zcomp.c`.

## Risks
- Missing a backend object here would create a config-visible option that never links its implementation.
- Reordering is usually harmless, but omitting `zcomp.o` or `zram_drv.o` would break the module's core symbol set.

## Test/Build Signals
- The primary signal is the final `zram.o` link succeeding with the expected backend objects.
- Configuration-driven builds should show the object list changing as backend symbols toggle on or off.
