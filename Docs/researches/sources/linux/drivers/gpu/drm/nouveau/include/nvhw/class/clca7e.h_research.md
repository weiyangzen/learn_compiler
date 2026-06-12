# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/clca7e.h

## Purpose
Defines the NVCA7E display window/image channel methods for setting notifier control, surface size, storage layout, format parameters, context DMA, offsets, point-in/source coordinates, and composition-related flags.

## Important APIs/Data Structures
- Macro/register families: `NVCA7E_SET_NOTIFIER`, `NVCA7E_SET_SIZE`, `NVCA7E_SET_STORAGE`, `NVCA7E_SET_PARAMS`, `NVCA7E_SET_PLANAR`, `NVCA7E_SET_POINT`, `NVCA7E_SET_PRESENT`, `NVCA7E_SET_ILUT`, `NVCA7E_SET_SURFACE`.
- Defines 127 non-guard macro entries in this header.

## Control Flow
Window programming code writes size, storage, format, context DMA, and address/point fields through these method constants before the paired display core update path makes the new window state visible.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with Nouveau display push-buffer programming for the `CLCA7E` class.
- Field macros are consumed through DRF/NVVAL helpers when packing method words.
- Main method families present: `NVCA7E_SET_NOTIFIER`, `NVCA7E_SET_SIZE`, `NVCA7E_SET_STORAGE`, `NVCA7E_SET_PARAMS`, `NVCA7E_SET_PLANAR`, `NVCA7E_SET_POINT`, `NVCA7E_SET_PRESENT`, `NVCA7E_SET_ILUT`, `NVCA7E_SET_SURFACE`.

## Risks
Format and layout encodings are hardware ABI values. A wrong value can silently reinterpret pixels, choose an invalid block height, swap chroma planes, or send surface addresses to the wrong memory context.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
