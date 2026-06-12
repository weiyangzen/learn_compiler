# Research: sources/gcc/zlib/contrib/testzlib/testzlib.c

## Purpose
Implements a Windows-only benchmarking and round-trip validation program for zlib compression and decompression. It measures wall-clock time, high-resolution performance-counter time, and cycle-counter deltas for blockwise `deflate()` and `inflate()` runs on a whole input file.

## Important APIs/data structures
- Timing helpers: `MyDoMinus64()`, `BeginCountRdtsc()`, `GetResRdtsc()`, `BeginCountPerfCounter()`, `GetMsecSincePerfCounter()`.
- File loader: `ReadFileMemory()`.
- Main benchmark parameters: `BlockSizeCompress`, `BlockSizeUncompress`, `cprLevel`.
- zlib streaming object: `z_stream zcpr` reused in separate compress and decompress phases.
- Windows types and APIs: `LARGE_INTEGER`, `QueryPerformanceCounter()`, `QueryPerformanceFrequency()`, `GetTickCount()`, inline `rdtsc` accessors.

## Control flow
- `main()` parses filename plus optional block sizes and compression level.
- `ReadFileMemory()` loads the input file into memory and reports its size.
- Compression phase allocates a destination buffer sized above the source size, initializes `deflateInit()`, and repeatedly feeds at most `BlockSizeCompress` bytes while requesting `Z_SYNC_FLUSH` until the final chunk uses `Z_FINISH`.
- It records total compressed size, step count, and three timing measurements before cleaning up the deflate stream.
- Decompression phase reallocates the compressed buffer to its final size, allocates an output buffer, initializes `inflateInit()`, and repeatedly feeds at most `BlockSizeUncompress` bytes with `Z_SYNC_FLUSH` until inflate finishes.
- Final verification compares decompressed size and byte content with the original input and prints `compare ok` on success.

## Dependencies
- Hard dependency on `windows.h` and Microsoft-targeted intrinsics/inline assembly paths.
- Depends on public zlib APIs from `zlib.h`.
- Requires standard C library functions for I/O, memory allocation, and comparison.

## Integration points
- Acts as an empirical performance probe for zlib's streaming APIs rather than a unit test.
- Referenced by `testzlib.txt`, which explains how to assemble a Visual Studio solution from several contrib directories.
- Indirectly validates core `deflate()` and `inflate()` behavior through round-trip comparison.

## Risks
- Strong platform lock-in: this code is tailored to Windows and uses 32-bit inline assembly or x64-specific `__rdtsc` declarations.
- Error handling is thin; several allocations and zlib return codes are not exhaustively checked.
- Timing methodology mixes deprecated `GetTickCount()` with cycle and performance-counter measurements, so results are more illustrative than rigorous.
- Entire-file memory buffering and ad hoc output sizing make it a benchmark sample, not a production harness.

## Test/build signals
- Positive signal: performs end-to-end compress/decompress and verifies byte-for-byte equality.
- Build signal: `testzlib.txt` points users to a Visual Studio solution layout rather than a portable Makefile.
- The printed “step” counts and timing outputs are intended for manual inspection, not automated regression gating.
