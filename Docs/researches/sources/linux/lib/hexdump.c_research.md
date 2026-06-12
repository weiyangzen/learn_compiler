# Research: sources/linux/lib/hexdump.c

## Purpose

This file provides hexadecimal conversion and dump formatting helpers. It supports constant-time hex digit decoding for sensitive inputs, binary-to-hex conversion, single-line dump formatting, and optional printk-based multi-line dump output.

## Important APIs/Data Structures

- `hex_asc[]` and `hex_asc_upper[]` are exported lowercase and uppercase digit tables.
- `hex_to_bin()` converts one ASCII hex character to a nibble or `-1`.
- `hex2bin()` converts pairs of hex characters into bytes.
- `bin2hex()` writes byte values as lowercase hex and returns the advanced destination pointer.
- `hex_dump_to_buffer()` formats up to one row of bytes as grouped hex plus optional ASCII.
- `print_hex_dump()` is compiled under `CONFIG_PRINTK` and prints a full buffer with optional address, offset, or no prefix.

## Control Flow

`hex_to_bin()` uses arithmetic and bit operations rather than data-dependent branches or table lookups. `hex2bin()` decodes high and low nibbles per output byte and aborts on invalid input. `bin2hex()` packs each byte into two ASCII characters. `hex_dump_to_buffer()` normalizes row size and group size, limits formatting to one line, emits grouped 8/4/2-byte values using unaligned loads or byte values directly, pads to the ASCII column if requested, appends printable ASCII or dots, and returns either the actual length or the would-have-been length on truncation. `print_hex_dump()` chunks a buffer by row size, formats each row, and prints with the requested prefix style.

## Dependencies

- Uses ctype, errno, hex, kernel formatting, min/max, export, and unaligned-access helpers.
- `print_hex_dump()` depends on `CONFIG_PRINTK` and `printk()`.
- Grouped output relies on `get_unaligned()` to avoid alignment faults.

## Integration Points

- Conversion helpers are exported for cryptographic key loading, parsers, diagnostics, and other kernel code.
- Dump helpers integrate with kernel logging through `print_hex_dump()` and with callers that need formatted dump strings through `hex_dump_to_buffer()`.
- Prefix types such as `DUMP_PREFIX_ADDRESS` and `DUMP_PREFIX_OFFSET` are part of the surrounding kernel dump API.

## Risks

- `hex_dump_to_buffer()` only formats one line, truncating `len` to `rowsize`; callers dumping full buffers must loop or call `print_hex_dump()`.
- Group sizes are forced to 1 unless they are powers of two, at most 8, and evenly divide the line length.
- The return value follows snprintf-like truncation semantics, so callers must distinguish buffer content from required length.
- `print_hex_dump()` casts loop offsets to `int` for `remaining`, so very large lengths rely on practical kernel logging constraints.

## Test/Build Signals

- Exported symbols provide link-time coverage for conversion users.
- `CONFIG_PRINTK` controls whether `print_hex_dump()` is present.
- Runtime tests should cover invalid hex characters, odd/even pair conversion through `hex2bin()`, empty dumps, truncation returns, each group size, and ASCII enabled/disabled formatting.
