# Research: sources/linux/lib/zstd/compress/hist.h

## Purpose
`hist.h` declares the byte histogram API used by zstd FSE and Huffman compression. It defines workspace sizing, checked and fast counting entry points, a no-workspace simple counter, and an additive counter for callers that accumulate counts.

## Important APIs/Data Structures
- `HIST_count()` is declared as the precise checked histogram interface.
- `HIST_isError()` classifies returned error codes.
- `HIST_WKSP_SIZE_U32` and `HIST_WKSP_SIZE` define the required 1024-`unsigned` scratch area.
- `HIST_count_wksp()` performs checked counting using caller-provided aligned workspace.
- `HIST_countFast()` and `HIST_countFast_wksp()` trust input symbols are within the caller's maximum.
- `HIST_count_simple()` is a no-workspace direct counter for smaller or trusted inputs.
- `HIST_add()` increments an existing count table without clearing it.

## Control Flow
The header itself has no implementation flow, but it defines the contracts implemented by `hist.c`: callers provide a count table sized to `*maxSymbolValuePtr + 1`, receive an updated maximum symbol value, and use the return value as the frequency of the most common symbol. Workspace variants keep stack use low by requiring caller-owned scratch memory.

## Dependencies
- `../common/zstd_deps.h` provides `size_t`.
- Implementations depend on zstd common memory and error helpers, but those are intentionally not exposed here.

## Integration Points
- FSE compression uses the count table before normalization.
- Huffman compression uses the count table for tree construction and repeat-table validation.
- Compression heuristics use `return == srcSize` to detect single-symbol blocks and low largest-count values to reject likely incompressible input.

## Risks
- Fast APIs are unsafe if the source contains a byte greater than `*maxSymbolValuePtr`.
- Callers must provide a sufficiently large count table and aligned workspace for workspace variants.
- The declared `HIST_count()`/`HIST_countFast()` may be implemented elsewhere or omitted depending on the kernel zstd subset, so build coverage matters.

## Test/Build Signals
- Compile/link tests validate that all declared entry points used by the selected zstd objects are implemented.
- Unit tests should compare `HIST_count_simple()` and workspace paths for representative data.
- Error tests should verify small workspace and max-symbol-too-small behavior.
