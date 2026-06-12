# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/configuration.py

## Purpose
`configuration.py` stores mutable global configuration for one LLDB test-suite invocation.

## Important APIs/Data Structures
The module defines globals for the active `unittest.TestSuite`, category filtering, framework path, repeat count, compiler/toolchain paths, target triple/architecture, DWARF version, settings, test filters, skip/xfail regexes, verbosity, test roots, remote platform settings, SDK/build directories, module caches, result object, discovered test names, LLVM tools, libc++ paths, enabled plugins, MTE and arm64e flags, and CMake build type. Helper functions include `shouldSkipBecauseOfCategories`, `get_filecheck_path`, `get_nm_path`, `get_yaml2obj_path`, and `get_yaml2macho_core_path`.

## Control Flow
Most behavior is global state lookup. `shouldSkipBecauseOfCategories` checks inclusion categories first, then explicit skip categories. Tool-path helpers return configured paths only when they exist on disk.

## Dependencies
It imports `os`, `typing.Optional`, `unittest`, and `lldbsuite`.

## Integration Points
`dotest.py`, decorators, builders, and tests read and mutate this module extensively. It is the shared state bus for command-line parsing, test discovery, build command generation, skip decisions, and result reporting.

## Risks
Global mutable state makes ordering important and can leak across repeated suite runs. Some fields start as `None` and must be initialized by `dotest.parseOptionsAndInitTestdirs` or `setupSysPath` before builder/decorator use. Typos or inconsistent category names can silently skip or include tests.

## Test/Build Signals
Signals include correct category filtering, valid tool path resolution, correct build directories/module caches, and stable behavior when running with filters, remote platforms, or repeated counts. Misconfiguration appears as skipped tests, missing tool warnings, or builder failures.
