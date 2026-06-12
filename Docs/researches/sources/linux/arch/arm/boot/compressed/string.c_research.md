# Research: sources/linux/arch/arm/boot/compressed/string.c

## Purpose
Supplies a tiny self-contained string/memory library for the decompressor so it can link without the full kernel string implementation.

## Important APIs/Data Structures
Implements `memcpy`, `memmove`, `strlen`, `strnlen`, `memcmp`, `strcmp`, `memchr`, `strchr`, `strrchr`, and `memset`. Under `CONFIG_KASAN`, it also exports aliases `__memcpy`, `__memmove`, and `__memset` so KASAN redirections still resolve inside the decompressor build.

## Control Flow
Each routine is intentionally simple and linear. `memcpy` uses a small manual unroll, `memmove` selects forward copy or reverse copy based on overlap, string-length helpers scan to NUL or count exhaustion, and the search/compare functions stop at the first match or difference.

## Dependencies
Depends on `<linux/string.h>` but intentionally disables fortify via `__NO_FORTIFY`. The file is linked only into the decompressor, not the main kernel string library, and is aware of KASAN macro remapping side effects.

## Integration Points
These helpers back generic C code in `misc.c`, decompression backends, and any early boot utility paths that need libc-like primitives before the real kernel runtime exists. The KASAN aliasing logic prevents configuration-dependent link breakage.

## Risks
Because these are minimalist reimplementations, they can drift from optimized or hardened kernel semantics if callers start depending on edge behavior the decompressor does not provide. Any bug here directly affects decompression correctness and may corrupt memory without much visibility.

## Test/Build Signals
Build signals include successful linking with or without `CONFIG_KASAN`. Runtime signals are indirect but critical: decompression, DT fixups, and boot messages all rely on these helpers behaving correctly under overlap and bounds-sensitive workloads.
