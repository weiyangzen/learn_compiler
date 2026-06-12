# Research: sources/linux/arch/sparc/lib/bitext.c

## Purpose
Bitmap string allocator used by SPARC code that needs contiguous bit ranges with optional alignment and page-color awareness.

## Important APIs/Data Structures
- Main APIs: `bit_map_string_get`, `bit_map_clear`, and `bit_map_init`.
- Important data fields referenced directly from `struct bit_map`: `map`, `size`, `lock`, `used`, `first_free`, `last_off`, `last_size`, and `num_colors`.

## Control Flow
Allocation first normalizes alignment versus page-color mode, validates arguments, and then scans forward from either `first_free` or `last_off` using `find_next_zero_bit`. Once a candidate aligned offset is found, it linearly checks the requested run, sets the bits with `bitmap_set`, and updates allocator cursors. Clear walks the range bit-by-bit, BUGs if a supposedly allocated bit was already clear, and updates `first_free`/`used`.

## Dependencies
Dependencies are `linux/string.h`, `linux/bitmap.h`, `asm/bitext.h`, plus the lock and bitmap APIs supplied by the kernel. Build-visible context: `lib-$(CONFIG_SPARC32) += muldi3.o bitext.o`

## Integration Points
This helper provides a simple colored contiguous-bit allocator for architecture code that wants a reusable bookkeeping layer instead of open-coding bitmap scans.

## Risks
The file deliberately BUGs on invalid parameters and on allocation-map corruption. Its linear probing strategy is also workload-sensitive if the bitmap becomes fragmented.

## Test/Build Signals
The source is 128 lines long and exposes 0 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
