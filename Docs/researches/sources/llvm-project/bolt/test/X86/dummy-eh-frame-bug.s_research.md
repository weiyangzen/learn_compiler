# Research: sources/llvm-project/bolt/test/X86/dummy-eh-frame-bug.s

## Purpose
This regression test ensures BOLT does not allocate unmarked space for an original `.eh_frame` after `.text` when no `.eh_frame` update is needed.

## Important APIs/Data Structures
The file defines `nocfi_function`, which has no CFI, and `_start`, which has a small CFI region and calls `nocfi_function`.

## Control Flow
`_start` calls `nocfi_function`; `nocfi_function` immediately returns. The layout issue is section-level rather than control-flow-heavy.

## Dependencies
The test requires system Linux, `llvm-mc`, `ld.lld`, `llvm-bolt --funcs=nocfi_function`, `llvm-readelf --section-headers`, and `FileCheck`.

## Integration Points
It targets BOLT's output section allocation and `.eh_frame` preservation/update decisions when optimizing a function without CFI.

## Risks
Leaving phantom space after `.text` can corrupt section headers, confuse loaders/tools, or indicate that BOLT reserved stale EH frame bytes without marking them.

## Test/Build Signals
`llvm-readelf` must show the `.text` section followed immediately by the next section offset (`OFFSET + SIZE`), with no unmarked gap.

