# Research: sources/linux/lib/zstd/common/mem.h

## Purpose
`mem.h` centralizes zstd's fixed-width integer aliases and unaligned memory access helpers for the Linux kernel port. It provides native, little-endian, big-endian, and byte-swap primitives that entropy and block codecs use for compact bitstream and table encoding.

## Important APIs/Data Structures
- Type aliases define `BYTE`, `U8`, `S8`, `U16`, `S16`, `U32`, `S32`, `U64`, and `S64`.
- Platform helpers `MEM_32bits()`, `MEM_64bits()`, and `MEM_isLittleEndian()` expose compile-time size/endian assumptions as inline functions.
- Native helpers include `MEM_read16/32/64/ST()` and `MEM_write16/32/64()`.
- Little-endian helpers include `MEM_readLE16()`, `MEM_readLE24()`, `MEM_readLE32()`, `MEM_readLE64()`, `MEM_readLEST()`, and matching write functions.
- Big-endian helpers include `MEM_readBE32()`, `MEM_readBE64()`, `MEM_readBEST()`, and matching write functions.
- Swap helpers `MEM_swap32()`, `MEM_swap64()`, and `MEM_swapST()` wrap kernel byte-swap operations.

## Control Flow
The file is entirely inline helper code. Read functions use Linux unaligned accessors to fetch values safely from potentially unaligned compressed buffers. Endian-specific functions either directly use little/big-endian unaligned helpers or select 32-bit versus 64-bit size_t paths through `MEM_32bits()`.

Write functions mirror the reads and are used heavily when emitting zstd block headers, jump tables, bitstream containers, and entropy tables.

## Dependencies
- Linux headers provide `get_unaligned*()`, `put_unaligned*()`, `swab32`, `swab64`, fixed-width types, `size_t`, and `ptrdiff_t`.
- `debug.h` supplies static assert support for compile-time checks.

## Integration Points
- FSE and Huffman codecs use `MEM_write64()`, `MEM_writeLE16()`, and `MEM_writeLEST()` in table spreading and bitstream flushing.
- zstd frame and block code uses the little-endian helpers for on-wire format fields.
- `zstd_internal.h` relies on the byte aliases and copy helpers for wildcopy and block parsing.

## Risks
- The zstd format is little-endian for many fields; using native helpers where little-endian helpers are required would break portability.
- Several compression paths rely on intentional over-writes into sufficiently sized buffers; the underlying unaligned writes must remain safe for their documented scratch regions.
- `MEM_LITTLE_ENDIAN` is based on kernel endian macros; incorrect configuration would affect conditional helpers.

## Test/Build Signals
- Cross-endian and 32-bit/64-bit builds are the main validation signal.
- Bitstream tests that compare serialized bytes validate the LE/BE helpers indirectly.
- Sanitizer or debug builds should catch invalid alignment assumptions in callers, though this header itself uses unaligned-safe accessors.
