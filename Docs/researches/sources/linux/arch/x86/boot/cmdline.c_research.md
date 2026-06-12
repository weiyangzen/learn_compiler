# Research: sources/linux/arch/x86/boot/cmdline.c

## Purpose
This file implements the early real-mode kernel command-line parser used before normal kernel string and argument helpers are available.

## Important APIs/Data Structures
- Exported functions: `__cmdline_find_option()` and `__cmdline_find_option_bool()`.
- Local helper: `myisspace()`.
- Both functions operate through the segmented-memory access helpers from `boot.h` and treat the command line as a 16-bit-addressable buffer.

## Control Flow
- `__cmdline_find_option()` is a state machine with `st_wordstart`, `st_wordcmp`, `st_wordskip`, and `st_bufcpy` states.
- It scans tokens left to right, but because it keeps updating `len` and `buffer` when matches occur, the effective result for `option=value` is the last occurrence on the line.
- `__cmdline_find_option_bool()` uses a simpler three-state parser and returns the 1-based starting position of the matched boolean token.
- Both functions set `FS` to the command-line segment and read bytes through `rdfs8()`.

## Dependencies
- Depends on `boot.h` for `addr_t`, `set_fs()`, and `rdfs8()`.
- The caller-facing inline wrappers live in `boot.h`.

## Integration Points
- Real-mode setup code can query options before switching modes.
- The compressed boot wrapper in `boot/compressed/cmdline.c` reuses this file by including it directly after redefining the segment-access primitives.

## Risks
- The parser is deliberately tiny and not a full shell/parser implementation; changing tokenization rules can easily break established boot-parameter behavior.
- It assumes a 16-bit accessible command-line pointer; the inline wrappers reject pointers above 1 MiB in the real-mode path.
- The “last instance wins” behavior for `option=value` is encoded by scan strategy and should not be altered casually.

## Test/Build Signals
- Build signal is straightforward inclusion into both setup and compressed boot paths.
- Runtime validation comes from recognized kernel parameters during very early boot, especially boolean flags and repeated key/value options.
