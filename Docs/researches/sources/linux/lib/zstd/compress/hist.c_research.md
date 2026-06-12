# Research: sources/linux/lib/zstd/compress/hist.c

## Purpose
`hist.c` implements byte histogram counting for zstd entropy coding. It provides simple counting, additive counting, checked and unchecked workspace-based counting, and a four-way parallel counting strategy optimized for larger inputs.

## Important APIs/Data Structures
- `HIST_isError()` maps histogram result codes through zstd error handling.
- `HIST_add()` increments an existing count table without clearing it.
- `HIST_count_simple()` clears a count table, counts bytes directly, updates the largest observed symbol, and returns the largest frequency.
- `HIST_countFast_wksp()` trusts input symbols are within the requested max and uses either simple counting or parallel counting depending on size.
- `HIST_count_wksp()` validates symbols against `*maxSymbolValuePtr` when needed.
- `HIST_checkInput_e` selects trusted input versus max-symbol checking inside `HIST_count_parallel_wksp()`.

## Control Flow
Small inputs below the heuristic threshold use `HIST_count_simple()`. Larger inputs require a 4-byte aligned `HIST_WKSP_SIZE` workspace and are counted by `HIST_count_parallel_wksp()`, which maintains four 256-entry intermediate tables. The parallel path reads input in 16-byte stripes through four `MEM_read32()` loads, accumulates byte lanes into separate tables, counts the tail, merges the four tables, finds the largest count, determines the largest nonzero symbol, and copies results to the caller's count buffer.

`HIST_count_wksp()` uses the checked path when the caller supplies a maximum below 255, returning `maxSymbolValue_tooSmall` if the input exceeds it. Otherwise it delegates to the faster trusted path.

## Dependencies
- `mem.h` supplies `BYTE`, `U32`, `MEM_read32()`, and `ZSTD_memmove()`/`ZSTD_memset()` wrappers through included dependencies.
- `debug.h` supplies assertions and debug logging.
- `error_private.h` supplies `ERROR()` and error classification.
- `hist.h` declares the public histogram API and workspace sizes.

## Integration Points
- `fse_compress.c` relies on histograms before FSE count normalization.
- `huf_compress.c` uses histograms to decide compressibility, build Huffman trees, and validate repeated tables.
- The return value is used as a quick RLE and incompressibility signal by entropy compressors.

## Risks
- `HIST_countFast*()` trusts the maximum symbol value; misuse can index beyond the caller's count table.
- Workspace must be 4-byte aligned and large enough or an error is returned.
- The parallel path assumes byte alphabet size 256 and copies `countSize` based on the caller's max symbol value; callers must size `count` consistently.
- `HIST_count_simple()` asserts but does not robustly reject out-of-range symbols.

## Test/Build Signals
- Histogram tests should compare simple and workspace paths for identical counts and maximum symbols.
- Edge cases include empty input, single-symbol input, max symbol 0, max symbol below actual input, and large repeated inputs.
- Compression tests indirectly validate largest-count return behavior for RLE and incompressibility heuristics.
