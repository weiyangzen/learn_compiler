# Research: sources/linux/drivers/md/dm-vdo/numeric.h

## Purpose
`numeric.h` provides inline helpers to encode and decode signed and unsigned 16-, 32-, and 64-bit integers in little-endian form while advancing an offset into a byte buffer.

## Important APIs and Data Structures
- Decode helpers: `decode_s64_le()`, `decode_u64_le()`, `decode_s32_le()`, `decode_u32_le()`, and `decode_u16_le()`.
- Encode helpers: `encode_s64_le()`, `encode_u64_le()`, `encode_s32_le()`, `encode_u32_le()`, and `encode_u16_le()`.
- Each helper takes a buffer/data pointer and a mutable `size_t *offset`.

## Control Flow
- Decode functions read an unaligned little-endian value from `buffer + *offset`, store it in the output pointer, and increment offset by the encoded type width.
- Encode functions write the value at `data + *offset` in little-endian form and advance offset similarly.

## Dependencies
- Uses Linux `get_unaligned_le*()` and `put_unaligned_le*()` helpers, plus kernel integer types.

## Integration Points
- Supports compact serialization/deserialization code in UDS/VDO modules that walk structured byte buffers field by field.
- Avoids open-coded pointer arithmetic and endian conversions in callers.

## Risks
- No bounds checking is performed; callers must ensure the buffer has enough bytes for every operation.
- Signed helpers encode/decode through little-endian width operations; callers must ensure the target signed type representation is expected.

## Test/Build Signals
- Compile coverage is header-only.
- Tests should validate offset advancement, unaligned buffers, little-endian byte ordering, and signed round trips for negative values.
