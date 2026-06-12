# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/dwo-debug-file-search-paths-dwoname-absolute-compdir.c

## Purpose

This LLDB shell test verifies split DWARF lookup when `DW_AT_comp_dir` is absolute and the `.dwo` is moved to a search root while preserving its `DW_AT_dwo_name` subpath. The source program is intentionally tiny, with global `int num = 5` and `main`, so any debugger success depends on resolving the external `.dwo` file rather than on program behavior.

## Important APIs/Data Structures

The important test surface is the lit script, not C APIs: `%clang_host -g -gsplit-dwarf`, optional `-fdebug-prefix-map`, filesystem moves, `settings append target.debug-file-search-paths`, `breakpoint set`, `run`, and `p num`. The data under test is the skeleton CU's `DW_AT_comp_dir`, `DW_AT_dwo_name`, the relocated executable, and the relocated `.dwo` file.

## Control Flow

The test creates a temporary compilation tree, copies this file to `main.c`, builds a split-DWARF executable, relocates files to break the default DWO path, then launches LLDB in batch mode. builds from `a/b/c/d/main.c`, moves the program to `a/main`, moves the DWO to `%t.compdir/c/d`, appends `%t.compdir` to `target.debug-file-search-paths`, and prints `num`. `FileCheck` requires no degraded-debug warning and requires `(int) 5` from `p num`. The test proves LLDB can combine a configured search root with the DWO name path even though the original absolute compilation directory is stale.

## Dependencies

It depends on lit substitutions, the host Clang split-DWARF implementation, LLDB batch commands, `FileCheck`, and POSIX filesystem operations. Darwin is unsupported in these DWO-search tests; the symlink variant also excludes Windows because it requires Unix-style symlink behavior.

## Integration Points

The file integrates with LLDB's `SymbolFileDWARF` separate-debug-file resolution logic and with the `target.debug-file-search-paths` setting. It is part of the broader DWO path-resolution suite that checks binary-local, comp-dir-relative, search-root-relative, and basename fallback strategies.

## Risks

The fragile behavior is path normalization after relocation: a change to search order, symlink handling, relative comp-dir interpretation, or basename fallback can make LLDB miss the DWO or accidentally find it through the wrong path. The assertion only prints one global, so the warning check is essential to prove full debug data was located.

## Test and Build Signals

The lit signal is a successful `%clang_host` split-DWARF build followed by LLDB output without `unable to locate separate debug file (dwo, dwp)` and with `(int) 5`. Platform exclusions are part of the expected build signal.
