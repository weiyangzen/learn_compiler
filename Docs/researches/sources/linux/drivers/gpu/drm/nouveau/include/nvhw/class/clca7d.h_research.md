# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/clca7d.h

## Purpose
Defines the NVCA7D display core channel class method offsets and field encodings used to program atomic display updates, notifier behavior, interlocks, context DMA, scanout timing, cursor/state notification, and window/lock interactions for a new display generation.

## Important APIs/Data Structures
- Macro/register families: `NVCA7D_UPDATE_SPECIAL`, `NVCA7D_UPDATE_INHIBIT`, `NVCA7D_UPDATE_RELEASE`, `NVCA7D_UPDATE_FLIP`, `NVCA7D_UPDATE_FORCE`, `NVCA7D_SET_NOTIFIER`, `NVCA7D_SET_INTERLOCK`, `NVCA7D_SET_WINDOW`, `NVCA7D_SET_SURFACE`, `NVCA7D_SOR_SET`, `NVCA7D_WINDOW_SET`, `NVCA7D_HEAD_SET`.
- Defines 854 non-guard macro entries in this header.

## Control Flow
Consumers emit these method offsets into a push buffer in class-defined order. State setters such as notifier, interlock, context DMA, scanout, and processing controls are staged first; `NVCA7D_UPDATE` then commits the programmed state with optional special handling, interrupt inhibition, flip-lock, and fullscreen forcing bits.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with Nouveau display push-buffer programming for the `CLCA7D` class.
- Field macros are consumed through DRF/NVVAL helpers when packing method words.
- Main method families present: `NVCA7D_UPDATE_SPECIAL`, `NVCA7D_UPDATE_INHIBIT`, `NVCA7D_UPDATE_RELEASE`, `NVCA7D_UPDATE_FLIP`, `NVCA7D_UPDATE_FORCE`, `NVCA7D_SET_NOTIFIER`, `NVCA7D_SET_INTERLOCK`, `NVCA7D_SET_WINDOW`, `NVCA7D_SET_SURFACE`, `NVCA7D_SOR_SET`, `NVCA7D_WINDOW_SET`, `NVCA7D_HEAD_SET`.

## Risks
The header is pure numeric ABI. Incorrect bit ranges, method offsets, or enumerants can cause display flips to target the wrong lock, interlock with the wrong cursor/window, signal the wrong notifier state, or fail only on specific head/window combinations.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
