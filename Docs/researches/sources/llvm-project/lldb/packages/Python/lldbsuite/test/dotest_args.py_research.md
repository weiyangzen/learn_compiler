# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/dotest_args.py

## Purpose
`dotest_args.py` defines the command-line parser for the LLDB Python API test driver.

## Important APIs/Data Structures
`create_parser()` returns an `argparse.ArgumentParser` with grouped options for help, toolchain selection, test filtering, configuration, remote platform setup, runtime behavior, and test directories. It defines options such as `--triple`, `--compiler`, `--sysroot`, Darwin `--apple-sdk`, libc++ paths, `--make`, `--dsymutil`, `--llvm-tools-dir`, `-f`, `-p`, `--excluded`, category filters, framework/executable paths, DWARF/settings/repeat/log/build/module-cache options, plugin/MTE/arm64e flags, remote platform fields, and environment controls.

## Control Flow
Parser construction is straight-line. A local helper `X` adds boolean `store_true` options to the current group. Darwin-only Apple SDK support is added conditionally based on `sys.platform`.

## Dependencies
It imports `argparse`, `sys`, `os`, `textwrap`, and `configuration`; `os` and `configuration` are not directly used in the shown parser construction.

## Integration Points
`dotest.parseOptionsAndInitTestdirs()` calls `create_parser()` and maps parsed arguments into `configuration`, `lldbtest_config`, and environment variables.

## Risks
Because `prefix_chars="+-"` is used and help is custom, option behavior can differ from default argparse expectations. Adding an option here requires corresponding handling in `dotest.py`; otherwise it is parsed but ignored. Platform-conditional options can break scripts that pass Darwin-only options on non-Darwin hosts.

## Test/Build Signals
Signals include `dotest.py -h` output, successful parsing of build/test/filter/remote options, and correct downstream mutation in `dotest.py`. Parser errors or ignored options indicate integration gaps.
