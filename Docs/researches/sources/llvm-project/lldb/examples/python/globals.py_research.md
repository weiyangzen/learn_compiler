# Research: sources/llvm-project/lldb/examples/python/globals.py

## Purpose
This standalone script finds and prints global variables from object files or executables using LLDB's Python API. It demonstrates target creation, module lookup, symbol-table scanning, and debug-info global variable lookup.

## Important APIs/Data Structures
`get_globals(raw_path, options)` creates an `SBTarget`, retrieves the executable module, scans `module.symbols` for `eSymbolTypeData`, and uses `module.FindGlobalVariables(target, global_name, lldb.UINT32_MAX)` to obtain `SBValue` globals. `globals(command_args)` parses `--arch` and `--platform` options and processes each path.

## Control Flow
The CLI creates `lldb.debugger = lldb.SBDebugger.Create()` and calls `globals(sys.argv[1:])`. For each path, the script expands `~`, creates a target with optional arch/platform, finds data symbols, de-duplicates symbol names, queries matching global variables, and prints name, value, type, address, file address, location, and size.

## Dependencies
It depends on LLDB Python bindings and standard modules `optparse`, `os`, `shlex`, and `sys`; `shlex` is imported but unused.

## Integration Points
This is not registered as an LLDB command. It is meant to be run externally with `PYTHONPATH` pointing to LLDB's Python package. It integrates with LLDB object-file/debug-info APIs rather than a live process.

## Risks
The function name `globals` shadows Python's built-in. The script assumes `lldb.debugger` is initialized and that `target.module[target.executable.basename]` resolves the desired module. It only scans symbols of type `eSymbolTypeData`, so globals without matching data symbols or stripped/debug-info-limited files may be missed. Errors from `CreateTarget` are not printed.

## Test/Build Signals
There are no tests. A manual smoke test is running it on a small debug-built executable with known globals and checking that expected global names and addresses are printed for default and explicit `--arch` cases.
