# Research: sources/linux/lib/bitmap-str.c

## Purpose
`bitmap-str.c` converts bitmaps to and from textual representations: hexadecimal masks, decimal lists/ranges, user buffers, and sysfs-friendly partial output buffers.

## Important APIs and Data Structures
- Public parsers: `bitmap_parse()`, `bitmap_parse_user()`, `bitmap_parselist()`, and `bitmap_parselist_user()`.
- Public printers: `bitmap_print_to_pagebuf()`, `bitmap_print_bitmask_to_buf()`, and `bitmap_print_list_to_buf()`.
- Internal parser state: `struct region` with start, end, group size, used bits, and bitmap width.
- Helpers parse numbers, `N`, `all`, ranges, and grouped range syntax like `0-1023:2/256`.

## Control Flow
User-buffer wrappers copy user input with `memdup_user_nul()` and delegate to the core parser. List parsing walks comma/whitespace-separated regions, validates each region against the bitmap size, then sets the requested bits. Hex parsing walks chunks from the end backward, converts up to 32 bits per chunk, stores into the bitmap with endian-specific handling, and checks overflow beyond `nmaskbits`.

Printing either writes a one-page `%*pb`/`%*pbl` format or allocates a full formatted string and slices it with `memory_read_from_buffer()` for bin_attribute-style reads.

## Dependencies
The file depends on bitmap operations, ctype helpers, errno/ERR_PTR, hex conversion, memory allocation, user-copy helpers, `memory_read_from_buffer()`, and the local `kstrtox.h` integer parser.

## Integration Points
Used by cpumask/nodemask-style sysfs interfaces and drivers that expose bitmaps as ABI strings. It pairs with `bitmap.c` for the underlying bit operations and allocation.

## Risks
- Partial list printing can return syntactically incomplete list fragments; callers must understand the documented bin_attribute limitations.
- Large bitmap list printing allocates an O(nbits) formatted string and may be expensive.
- Range parsing accepts dynamic `N`, so stored configuration can change meaning when bitmap size changes.
- The listed source contains a duplicated `static inline bool end_of_str(char c)` line that would block compilation if literal.

## Test/Build Signals
- Test hex parsing with whitespace, empty groups, overflow chunks, big-endian 64-bit handling, and tail clearing.
- Test list parsing with singletons, ranges, `all`, `N`, grouped ranges, bad delimiters, overflow, and out-of-range values.
- Build should catch the duplicated function signature in this subset.
