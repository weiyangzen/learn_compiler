# Research: sources/linux/include/linux/kdev_t.h

## Purpose
`kdev_t.h` defines kernel helpers for encoding, decoding, and formatting device numbers.

## Important APIs and Data Structures
It imports UAPI `dev_t` definitions, sets `MINORBITS` to 20 and `MINORMASK`, and defines `MAJOR()`, `MINOR()`, and `MKDEV()`. Formatting helpers are `print_dev_t()` and `format_dev_t()`. Encoding families include old 16-bit, new 32-bit, huge, and sysv variants.

## Control Flow
Device numbers are split or composed with shifts and masks. Old format validates major/minor below 256, new format packs low minor bits, major, and high minor bits, and sysv format uses 14 major and 18 minor bits.

## Dependencies
The header depends on `uapi/linux/kdev_t.h`, `sprintf()`, `dev_t`, fixed-width integer types, and `__always_inline`.

## Integration Points
Block and character device registration, filesystem on-disk metadata, stat output, and diagnostics use these helpers to translate between kernel `dev_t` and legacy/on-disk formats.

## Risks
Using an encoding format with insufficient major/minor range truncates device numbers. `print_dev_t()` includes a newline while `format_dev_t()` does not, which matters for callers composing output.

## Test/Build Signals
Build signals come from broad device/filesystem users. Runtime signals include correct `stat` device numbers, filesystem encode/decode compatibility, and formatted major:minor diagnostics.
