# Research: sources/linux/drivers/net/ppp/bsd_comp.c

## Purpose
This file implements the PPP BSD-Compress CCP backend. It adapts BSD LZW-style compression to PPP packet streams, registers a `struct compressor` for `CI_BSD_COMPRESS`, and maintains synchronized compression dictionaries for compressed and incompressible PPP frames.

## Important APIs/Data Structures
- `struct bsd_dict` stores dictionary hash entries, prefix/suffix keys, reverse code mapping, and hash-table position metadata.
- `struct bsd_db` is the compressor/decompressor state: hash table sizing, current code width, sequence number, MRU, ratio accounting, statistics, dictionary, and decompressor string lengths.
- `bsd_alloc()`, `bsd_comp_alloc()`, and `bsd_decomp_alloc()` validate CCP options and allocate dictionary and decompressor length tables.
- `bsd_compress()`, `bsd_decompress()`, and `bsd_incomp()` implement the compressor, decompressor, and dictionary update path for uncompressed packets.
- `ppp_bsd_compress` is the compressor registration table consumed by the generic PPP compressor registry.

## Control Flow
Module init calls `ppp_register_compressor(&ppp_bsd_compress)`. During PPP CCP negotiation, `ppp_generic.c` calls the allocation and init callbacks through `PPPIOCSCOMPRESS` and CCP ConfAck processing.

On transmit, `bsd_compress()` accepts only suitable network protocol values, emits a PPP compressed-frame header with sequence number, walks the LZW dictionary, expands code width as needed, and may emit a `CLEAR` code when `bsd_check()` decides the compression ratio degraded. It returns zero when output would not fit or compression is not worthwhile.

On receive, `bsd_decompress()` validates the sequence number, rebuilds the PPP header, decodes variable-width codes, updates dictionary and length metadata, handles `CLEAR` only at packet end, enforces output size, updates ratio accounting, and returns `DECOMP_ERROR` or `DECOMP_FATALERROR` depending on the failure class. `bsd_incomp()` updates receive dictionary state by invoking the compressor path with no output buffer.

## Dependencies
- PPP definitions and compressor ABI from `linux/ppp_defs.h` and `linux/ppp-comp.h`.
- Generic PPP compressor registration functions exported by `ppp_generic.c`.
- Kernel allocation APIs, including `kzalloc_obj`, `vmalloc_array`, `vfree`, and `kfree`.
- Endianness definitions for dictionary key layout.

## Integration Points
- `ppp_generic.c` finds this module through the compressor type `CI_BSD_COMPRESS` and module alias `ppp-compress-<CI_BSD_COMPRESS>`.
- The generic receive path calls `decompress()` for `PPP_COMP` frames and `incomp()` for uncompressed frames so dictionary state stays synchronized.
- Statistics are exposed through `comp_stat`/`decomp_stat` and can flow to PPP compression stats ioctls.

## Risks
- Compressor and decompressor dictionaries must evolve identically across compressed and incompressible packets; sequence mismatches and lost incompressible updates break the stream.
- Variable-width code handling, `CLEAR` timing, and hash-table invalidation are dense and sensitive to off-by-one errors.
- Large dictionary sizes use vmalloc and can fail under memory pressure.
- Some failures intentionally return `DECOMP_FATALERROR`, which causes the generic PPP layer to mark fatal decompression state and effectively bring compression down.

## Test/Build Signals
- Build requires `CONFIG_PPP_BSDCOMP` and the generic PPP compressor exports.
- Runtime registration should log successful BSD compression module registration.
- Useful tests include CCP option validation for 9 through 15 bit dictionaries, compressible and incompressible packet streams, dictionary clear events, sequence mismatch handling, MRU overflow, and stats reporting through PPP compression stats.
