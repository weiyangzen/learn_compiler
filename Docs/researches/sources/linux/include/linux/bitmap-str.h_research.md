# Research: sources/linux/include/linux/bitmap-str.h

## Purpose
This header declares bitmap string formatting and parsing helpers for converting kernel bitmaps to and from textual representations.

## Important APIs/Data Structures
The file declares `bitmap_parse_user()`, `bitmap_parse()`, `bitmap_parselist()`, and `bitmap_parselist_user()` for text-to-bitmap conversion. It also declares `bitmap_print_to_pagebuf()`, `bitmap_print_bitmask_to_buf()`, and `bitmap_print_list_to_buf()` for bitmap-to-text output with page-buffer or offset/count semantics. It does not define persistent data structures.

## Control Flow
Callers pass a bitmap buffer and bit count to formatting helpers to produce textual output, or pass text into parsing helpers to fill a bitmap. The implementation outside this header owns validation and syntax handling.

## Dependencies
It depends on Linux bitmap and string conventions through surrounding includes in implementation users.

## Integration Points
Sysfs/debugfs attributes, CPU/node masks, driver configuration, diagnostics, and test code use textual bitmap conversion to exchange bitsets with userspace or logs.

## Risks
Risks include output buffer truncation, accepting malformed ranges, mismatched bit counts between parser and storage, and confusing list-style strings with raw hex bitmap strings.

## Test/Build Signals
Tests should cover empty bitmaps, single bits, ranges, high-bit boundaries, invalid syntax, truncation behavior, and parse/format round trips.
