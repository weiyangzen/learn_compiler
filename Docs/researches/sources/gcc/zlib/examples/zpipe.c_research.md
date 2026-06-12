# Research: sources/gcc/zlib/examples/zpipe.c

## Purpose
This is the canonical small example showing correct streaming use of `deflate()` and `inflate()` on `FILE *` sources and sinks. It serves as instructional code for chunked compression, chunked decompression, and basic zlib error handling.

## Important APIs/Data Structures
- `def(FILE *source, FILE *dest, int level)` wraps `deflateInit`, `deflate`, and `deflateEnd`.
- `inf(FILE *source, FILE *dest)` wraps `inflateInit`, `inflate`, and `inflateEnd`.
- `zerr(int ret)` maps zlib return codes to user-facing diagnostics.
- The only persistent state is a stack `z_stream` plus `in[CHUNK]` and `out[CHUNK]` buffers.

## Control Flow
`def()` reads source chunks with `fread()`, chooses `Z_NO_FLUSH` or `Z_FINISH`, and loops on `deflate()` until the output buffer is no longer full before writing produced bytes to `dest`. `inf()` mirrors that structure with `inflate(..., Z_NO_FLUSH)`, treating `Z_NEED_DICT`, `Z_DATA_ERROR`, and `Z_MEM_ERROR` as terminal failures. `main()` selects compression by default, decompression for `-d`, and otherwise prints usage.

## Dependencies
- `stdio.h` for file I/O, `string.h` for option parsing, and `assert.h` for documenting zlib invariants.
- `zlib.h` for stream types and compression/decompression entry points.
- Optional `setmode()` support prevents newline conversion on DOS-family platforms.

## Integration Points
The example integrates through public zlib APIs only and is suitable as a drop-in starting point for applications that need manual stream management instead of `gz*`. Because it uses ordinary `FILE *` handles and no internal headers, it is portable across zlib builds.

## Risks
- It is deliberately minimal: there is no support for gzip headers, dictionaries, seeking, metadata, or partial-stream recovery.
- Assertions document assumptions but disappear in release builds, so they are not runtime guards.
- `main()` only exposes two modes and reports errors to `stderr`; embedding code should replace those policy decisions.

## Test/Build Signals
- The file is a standalone example program with `main()`.
- Comments describe version history and DOS text-mode precautions, which are practical build signals for legacy targets.
- Successful use is expected via shell pipelines like `zpipe < in > out` and `zpipe -d < in > out`.
