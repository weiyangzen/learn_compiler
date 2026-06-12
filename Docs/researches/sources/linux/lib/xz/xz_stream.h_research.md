# Research: sources/linux/lib/xz/xz_stream.h

## Purpose
`xz_stream.h` defines `.xz` container-format constants, variable-length integer limits, integrity-check IDs, and the `xz_crc32()` mapping used by the stream decoder.

## Important APIs and Data Structures
- Stream constants: `STREAM_HEADER_SIZE`, `HEADER_MAGIC`, `HEADER_MAGIC_SIZE`, `FOOTER_MAGIC`, and `FOOTER_MAGIC_SIZE`.
- VLI definitions: `vli_type`, `VLI_MAX`, `VLI_UNKNOWN`, and `VLI_BYTES_MAX`.
- `enum xz_check` defines supported/known check IDs: none, CRC32, CRC64, and SHA256.
- `XZ_CHECK_MAX` caps valid check IDs.
- In kernel builds without internal CRC32, `xz_crc32()` maps to a wrapper around `crc32_le()`.

## Control Flow
This header does not run code directly. It supplies constants used by `xz_dec_stream.c` to parse stream headers, footers, block/index fields, and integrity-check metadata. The CRC macro complements inputs and outputs to match the XZ CRC32 convention.

## Dependencies
The CRC mapping depends on `linux/crc32.h` when building in-kernel with `XZ_INTERNAL_CRC32` disabled. The rest of the header depends on integer types provided by the including environment.

## Integration Points
`xz_dec_stream.c` uses these constants for header/footer magic checks, footer backward-size validation, VLI parsing, check-type validation, and CRC calculations. `xz_crc32.c` provides the internal implementation when the macro mapping is not used.

## Risks
- Magic, VLI, or check-ID constants must match the XZ file format exactly.
- Changing `vli_type` to a smaller type is documented as experimental and constrains supported file sizes and error detection.
- CRC complement semantics must stay consistent between macro and internal implementations.

## Test/Build Signals
- Tests should validate stream header/footer parsing, VLI boundary behavior, unsupported check IDs, and CRC32 equivalence between the macro-backed and internal implementations.
- Build should cover `XZ_INTERNAL_CRC32` enabled and disabled paths.
