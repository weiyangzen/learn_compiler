# Research: sources/linux/fs/xfs/scrub/bitmap.h

## Purpose
This header declares sparse bitmap types and operations used throughout XFS scrub and repair. It provides both 64-bit and 32-bit interval bitmap APIs.

## Important APIs and Data Structures
- `struct xbitmap64` and `struct xbitmap32` each wrap an `rb_root_cached`.
- Lifecycle: `xbitmap64_init`, `xbitmap64_destroy`, `xbitmap32_init`, `xbitmap32_destroy`.
- Mutation: `set`, `clear`, and `disunion` for both widths.
- Inspection: `hweight`, `walk`, `empty`, `test`, and `xbitmap32_count_set_regions`.

## Control Flow
Users initialize a bitmap, add or remove ranges, optionally subtract another bitmap, walk set runs through callbacks, and destroy the bitmap. Walk callbacks return zero to continue or any nonzero value to stop; `-ECANCELED` is reserved as a caller-controlled stop value.

## Dependencies
The header depends on Linux rb tree types and the implementation in `bitmap.c`. It is intentionally generic and not tied to a specific XFS block or inode type.

## Integration Points
AG header repair, allocation repair, bmap repair, and typed wrappers use these APIs to stage block and inode range sets. The 32-bit API is wrapped by `agino_bitmap.h`; other files use block-specialized wrappers.

## Risks
The API does not validate semantic ranges; callers must use the correct width and avoid mutation during walks. Callback return values are propagated directly, so callers must distinguish expected cancellation from real errors.

## Test and Build Signals
Compile coverage should catch API drift between declarations and `bitmap.c`. Runtime coverage should exercise both widths through repair scenarios that set, clear, subtract, and walk sparse ranges.
