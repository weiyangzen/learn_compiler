# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwp-index-cache.cpp

## Purpose
This C++ test verifies interaction between DWP-backed split DWARF and LLDB's on-disk index cache. It covers binaries with no accelerator names and binaries with only partial pubnames coverage.

## Important APIs/Data Structures
The source is compiled twice per scenario with `-gsplit-dwarf -gdwarf-5`, once as `MAIN=1` and once as `MAIN=0`. Generated structures include `.dwo` files, merged `.dwp` packages, optional `.debug_names` from `-gpubnames`, and LLDB index-cache directory entries.

## Control Flow
For the `nonames` case, both objects omit pubnames, are linked, packaged with `llvm-dwp`, loose DWO files are removed, and LLDB preloads symbols with `symbols.enable-lldb-index-cache true`. The cache directory listing is checked with `FULL`. The process repeats for `somenames`, where only one object has pubnames, and the cache listing is checked with `PARTIAL`.

## Dependencies
Requires `lld`. Depends on clang, lld, `llvm-dwp`, LLDB settings, filesystem cache behavior, `ls`, and FileCheck.

## Integration Points
This integrates split-DWARF DWP loading with LLDB's index-cache policy and partial accelerator-index detection.

## Risks
Risks include failing to cache DWP-derived indexes, treating partial pubnames as a complete index, or depending on loose `.dwo` files after they are removed.

## Test and Build Signals
Passing signals are the expected cache-directory entries under the `FULL` and `PARTIAL` FileCheck prefixes after LLDB preloads symbols.
