# Research: sources/linux/sound/pci/asihpi/hpidspcd.h

## Purpose

`hpidspcd.h` declares the firmware file header, firmware reader state, and DSP-code reader APIs used by ASI HPI backend bootloaders.

## Important APIs and Data Structures

- `struct code_header` describes the DSP firmware file: total byte size including header, type tag, adapter model, firmware version, and checksum.
- A compile-time assert requires `struct code_header` to be exactly 20 bytes.
- `struct dsp_code` stores a copy of the header, total word count, current read word count, and private loader state.
- `hpi_dsp_code_open()` prepares a `struct dsp_code` for a requested adapter and returns an OS error code through `pos_error_code`.
- `hpi_dsp_code_close()` releases resources.
- `hpi_dsp_code_rewind()` returns the reader to the first payload word after the header.
- `hpi_dsp_code_read_word()` and `hpi_dsp_code_read_block()` provide sequential word/block access to firmware content.

## Control Flow

The declared flow is open, read records until the backend reaches a sentinel or an error, optionally rewind and read again for verification, then close. The reader tracks progress in 32-bit words, with `block_length` covering the whole file including header and `word_count` starting immediately after `struct code_header`.

## Dependencies

The header includes `hpi_internal.h` for integer types, HPI errors, OS types, and `compile_time_assert`. The implementation uses a private `struct dsp_code_private` not exposed here.

## Integration Points

`hpi6000.c` and `hpi6205.c` include this header to bootload DSP firmware. `hpidspcd.c` implements the APIs and uses `hpi_version.h` to validate firmware compatibility. The firmware header format must match the producer referenced in the comments and the backend record readers.

## Risks

The header/file format is ABI-sensitive. If `struct code_header` packing or size changes, existing firmware images will no longer parse correctly. The checksum field is part of the format, but the listed implementation does not validate it. Callers must respect sequential access and bounds errors and must avoid closing an unopened or failed `struct dsp_code`.

## Test and Build Signals

Build signals include the compile-time header-size assert passing and all backend bootloaders compiling against these prototypes. Runtime signals include successful open/read/rewind/close cycles, correct detection of malformed or truncated firmware files, and backend verification passes reading the same blocks after rewind.
