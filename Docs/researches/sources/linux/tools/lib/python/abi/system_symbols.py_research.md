# Research: sources/linux/tools/lib/python/abi/system_symbols.py

## Purpose

`system_symbols.py` walks a live or alternate sysfs tree and checks whether discovered sysfs files are documented by parsed ABI regexes. It can also print a bounded reference graph and diagnostic hints for missing documentation.

## Important APIs and Data Structures

The main class is `SystemSymbols`. Key state includes `abi`, `root`, `aliases`, `files`, `sysfs`, `hints`, and `re_ignore`. Important methods include `graph_add_file()`, `print_graph()`, `_walk()`, `check_file()`, `_ref_interactor()`, `get_fileref()`, and `check_undefined_symbols()`.

## Control Flow

Initialization builds an ignore regex, announces the sysfs scan, and recursively walks sysfs. Files and symlinks are added to a graph keyed by path components, with symlink aliases stored as alternate names. `check_undefined_symbols()` parses ABI regexes, collects graph references, optionally dry-runs, chunks work, selects process or thread execution, checks each chunk with `check_file()`, prints progress on TTYs, and finally reports sorted missing paths.

## Dependencies

The module depends on `os`, `re`, `sys`, `concurrent.futures`, `datetime`, random shuffling, and `AbiDebug`. It relies on an ABI parser object that exposes `parse_abi()`, `get_regexes()`, debug flags, logging, and optional search regex state.

## Integration Points

It is designed to work with `AbiRegex`, because `check_file()` calls `get_regexes()`. It complements `abi_parser.py` output by validating documentation coverage against the running system.

## Risks

The `_walk()` method returns from the current directory when an ignored path is found, so ignore matching must be precise. Multiprocessing can consume memory when chunks are large. Live sysfs content is permission- and configuration-dependent, and debug/tracing/cgroup areas are deliberately skipped.

## Test and Build Signals

Signals include successful sysfs traversal without recursion loops, dry-run output listing references, bounded worker counts, useful missing-symbol reports, and optional hint output showing tested regexes for unmatched files.
