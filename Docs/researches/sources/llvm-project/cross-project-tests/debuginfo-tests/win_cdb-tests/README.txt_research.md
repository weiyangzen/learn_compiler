# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/win_cdb-tests/README.txt

## Purpose

`README.txt` documents the intended shape of Windows CDB debug-info integration tests for clang, lld, and the Microsoft command-line debugger. It explains why this suite exists separately from GDB and LLDB based tests.

## Important APIs/Data Structures

- The example uses `%clang_cl`, `-fuse-ld=lld`, and `/Z7`-style debug info generation through `-Z7`.
- `%cdb -cf` runs a generated debugger command script.
- `FileCheck` validates debugger output with `DEBUGGER` and `CHECK` prefixes.

## Control Flow

A prospective test compiles a source file, extracts `DEBUGGER:` commands from comments into a script, runs `cdb` against the executable, and pipes debugger output to `FileCheck`.

## Dependencies

The documented workflow depends on an MSVC/Windows SDK environment, clang-cl, lld-link, CDB, grep, sed, and FileCheck substitutions supplied by lit.

## Integration Points

The README pairs with `win_cdb-tests/lit.local.cfg.py`, which enables the directory only for MSVC configurations. It also relies on parent `lit.cfg.py` defining `%cdb` when running under MSVC.

## Risks

The directory currently documents an example pattern rather than active tests. CDB command syntax and Windows SDK install paths are external dependencies, so tests can be brittle across hosts.

## Test/Build Signals

There is no executable test in this file. The expected signal for future tests is successful clang/lld compilation followed by CDB output matching the embedded FileCheck prefixes.
