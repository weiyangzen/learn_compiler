# Research: sources/llvm-project/compiler-rt/lib/dfsan/scripts/build-libc-list.py

## Purpose
This Python helper generates DFSan ABI-list entries for functions exported by uninstrumented runtime libraries. Its output is intended to be merged into a list like `libc_ubuntu1404_abilist.txt`, marking libc, compiler builtins, and related support-library functions as `uninstrumented`.

## Important APIs/Data Structures
The main API is `defined_function_list(lib)`, which invokes `readelf -s -W` and returns non-local defined `FUNC` or `IFUNC` symbols. Command-line inputs are collected with `optparse`: repeated `--lib-file=PATH` values provide libraries, and `--error-missing-lib` switches missing-library warnings into a nonzero exit.

## Control Flow
The script validates that at least one library was supplied, then loops over every requested path. Existing files are scanned with `readelf`, missing files emit warnings, and a missing-library flag is recorded. If `--error-missing-lib` was set and any file was absent, the script exits with failure. Otherwise it sorts the unique symbol set and prints `fun:<name>=uninstrumented` for each.

## Dependencies
It depends on the host `readelf` tool, Python's `subprocess`, `os`, `sys`, and `optparse` modules, and GNU-style `readelf -s -W` column layout. The parsing uses fixed column offsets for type, binding, section, and name extraction rather than an ELF parser.

## Integration Points
Generated output feeds DFSan ABI-list files consumed by compiler instrumentation. The long usage comment documents the runtime-library set expected for glibc-based x86_64 systems, including dynamic libraries, nonshared libc/pthread archives, and GCC support libraries.

## Risks
Fixed-width parsing is brittle across unexpected `readelf` output formats, localization, or symbol table changes. It strips symbol versions at `@`, which is correct for ABI-list names but can hide version-specific differences. Missing libraries only fail when explicitly requested, so automation should pass `--error-missing-lib` if completeness matters.

## Test/Build Signals
Signals include a nonempty sorted list of `fun:` records, failure on bad `readelf` exit codes, warnings or failure for absent libraries as configured, and DFSan tests/builds accepting the generated ABI list without unresolved uninstrumented-call surprises.
