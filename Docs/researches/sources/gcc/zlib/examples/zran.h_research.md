# Research: sources/gcc/zlib/examples/zran.h

## Purpose
This header exposes the public-facing data contract for the `zran.c` random-access example. It lets external code treat the index builder and extractor as a small reusable API instead of a monolithic demo.

## Important APIs/Data Structures
- `point_t` stores the logical output offset, compressed-file offset, pending-bit count, and a 32 KiB saved window.
- `struct deflate_index` stores the number of points, inflate mode, total uncompressed length, and the dynamically allocated point list.
- `deflate_index_build()`, `deflate_index_extract()`, and `deflate_index_free()` are the full exported API surface.

## Control Flow
There is no executable logic in the header. Its comments define the intended lifecycle: build an index in one sequential pass, reuse it for random extraction requests, and free it when finished.

## Dependencies
- `stdio.h` is needed because the API is file-handle based.
- `zlib.h` is included for `ptrdiff_t`-adjacent zlib type usage and consistency with the implementation.
- The header assumes `off_t` is available from the compilation environment used for zlib examples.

## Integration Points
Applications include this header to call the implementation in `zran.c`. Its data structures are intentionally serializable in a way an `inflateCopy()` snapshot is not, which is the key design difference called out by the implementation comments.

## Risks
- `point_t` embeds a 32 KiB window inline, so copying or persisting large indexes can be expensive.
- The API is example-quality and does not abstract away host types like `off_t`, `size_t`, and `FILE *`, which can complicate cross-platform callers.
- Since this is not an installed zlib public header, downstream code should not assume long-term ABI stability.

## Test/Build Signals
- Header comments specify exact success and error conventions for the paired implementation.
- No standalone build behavior exists here; correctness is signaled through successful compilation with `zran.c` and through extraction results.
