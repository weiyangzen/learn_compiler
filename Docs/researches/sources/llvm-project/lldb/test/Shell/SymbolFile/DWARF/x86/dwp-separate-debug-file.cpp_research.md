# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwp-separate-debug-file.cpp

## Purpose
This LLDB shell test verifies split DWARF lookup when the main executable is stripped and points at a separate debug file through GNU debuglink. It covers both DWARF v4 and v5, `.dwp` naming variants, index-cache reuse, build-id/debug-file-search-path behavior, and missing-DWP diagnostics.

## Important APIs/data structures
The source program defines `struct A { int x = 47; }` and global `A a`, which are the observable debug objects. The test exercises LLDB commands `target variable`, `FindTypes('::A')`, `statistics dump`, breakpoint setting, and DWARF split logging.

## Control flow
Each RUN block compiles split-DWARF objects, links them, packages `.dwo` into `.dwp`, removes direct `.dwo` files, and strips/moves debug files. LLDB is then invoked against stripped binaries or `.debug` files to confirm it locates or reports DWP state correctly.

## Dependencies
The test requires `lld` and `python`, and uses `%clangxx`, `ld.lld`, `llvm-dwp`, `llvm-objcopy`, `%lldb`, and `FileCheck`.

## Integration points
It targets LLDB's `SymbolFileDWARF`, split-DWARF search paths, separate debug file resolution, LLDB index cache serialization/deserialization, and command-line debugger startup.

## Risks
Regressions can appear as stale index-cache entries that reference unavailable DWO data, wrong `.dwp` path precedence, crashes during lazy type completion, or missing degraded-debugging diagnostics.

## Test/build signals
Passing output includes `Searching for DWP using:`, `Found DWP file:`, `(A) a = (x = 47)`, cache statistics showing parsed DWARF behavior, and `Unable to locate for DWP file for:` when the packaged debug file is removed.
