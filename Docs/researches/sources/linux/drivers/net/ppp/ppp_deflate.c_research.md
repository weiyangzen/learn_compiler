# Research: sources/linux/drivers/net/ppp/ppp_deflate.c

## Purpose
This file implements PPP Deflate compression and decompression as a generic PPP CCP compressor backend. It adapts kernel zlib streams to the PPP compressor ABI and registers both the standard and draft Deflate compressor IDs.

## Important APIs/Data Structures
- `struct ppp_deflate_state` stores Deflate sequence number, window size, PPP unit, MRU, debug flag, zlib stream, and compression statistics.
- `z_comp_alloc()` and `z_decomp_alloc()` validate CCP options, allocate state, allocate zlib workspaces, and initialize raw Deflate streams.
- `z_compress()` emits a `PPP_COMP` frame with a Deflate sequence number and compressed payload.
- `z_decompress()` validates sequence numbers, inflates data, reconstructs the PPP header and protocol field, and enforces output size.
- `z_incomp()` updates decompressor history for uncompressed packets.
- `ppp_deflate` and `ppp_deflate_draft` register compressor IDs `CI_DEFLATE` and `CI_DEFLATE_DRAFT`.

## Control Flow
Module init registers the standard Deflate compressor and then the draft compressor; if the second registration fails it unregisters the first. During PPP negotiation, the generic layer allocates and initializes transmit or receive state through the compressor callbacks.

On transmit, `z_compress()` rejects unsupported PPP protocol values, reserves room for PPP header plus two-byte sequence number, feeds the payload into zlib with `Z_PACKET_FLUSH`, and returns zero when compression does not reduce size or output does not fit. On receive, `z_decompress()` checks packet length and sequence number, inflates the payload with room for protocol-field reconstruction, distinguishes recoverable and fatal decompression failures, updates stats, and returns the decompressed PPP frame length.

## Dependencies
- Generic PPP compressor ABI and registration functions from `ppp_generic.c`.
- Kernel zlib APIs: `zlib_deflateInit2`, `zlib_inflateInit2`, reset/end helpers, `zlib_deflate`, `zlib_inflate`, and `zlib_inflateIncomp`.
- vmalloc-backed zlib workspaces and normal kernel allocation helpers.
- Kconfig selects `ZLIB_INFLATE` and `ZLIB_DEFLATE` for `PPP_DEFLATE`.

## Integration Points
- `ppp_generic.c` uses module aliases `ppp-compress-<CI_DEFLATE>` and `ppp-compress-<CI_DEFLATE_DRAFT>` to request this backend during CCP setup.
- The generic receive path calls `incomp()` for uncompressed frames so the Deflate dictionary remains synchronized.
- Compressor stats feed PPP compression statistics ioctls through the generic layer.

## Risks
- Sequence-number synchronization is mandatory; mismatches return decompression errors and can force CCP reset handling.
- Output buffer overflow detection is subtle because the decompressor uses an extra byte to detect data beyond MRU.
- zlib workspace allocation can fail and must be cleaned up consistently.
- Protocol-field reconstruction must align with `ppp_generic.c` expectations that decompressed frames already carry an uncompressed protocol field.

## Test/Build Signals
- Build requires `CONFIG_PPP_DEFLATE`, zlib inflate/deflate support, and generic PPP exports.
- Runtime registration should report Deflate compression module registration.
- Tests should cover both compressor IDs, invalid CCP option lengths/method/window sizes, incompressible packets returning zero, sequence mismatch, MRU overflow, fatal inflate errors, and `z_incomp()` dictionary synchronization.
