# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llvm-prettyprinters/lldb/lit.local.cfg

## Purpose

`lit.local.cfg` scopes the LLDB pretty-printer tests to environments that can actually execute native LLDB debugging sessions. It also narrows the test suffix set for this directory.

## Important APIs/Data Structures

- `config.available_features` is queried for `native`.
- `lit.util.which("lldb")` checks that an LLDB executable is on the path.
- `config.unsupported` disables the directory when prerequisites are absent.
- `config.suffixes = [".test"]` limits test discovery to driver scripts.

## Control Flow

At lit configuration time, the file imports `lit.util`, evaluates the native and LLDB availability checks, marks the directory unsupported if either fails, then replaces inherited suffixes with `.test`.

## Dependencies

It depends on lit's Python configuration objects and on the host having a runnable `lldb`. It inherits higher-level substitutions and feature detection from `cross-project-tests/lit.cfg.py`.

## Integration Points

This local config gates the C++ fixtures in the directory, including formatter targets such as `expected.cpp`, `pointer-int-pair.cpp`, and `pointer-union.cpp`, through their associated `.test` scripts.

## Risks

Using `lit.util.which("lldb")` checks the path, while the parent config may also detect a built LLDB under `llvm_tools_dir`; mismatches can skip or enable tests unexpectedly. Replacing suffixes means adding a raw `.cpp` test here will not run unless referenced by a `.test` file.

## Test/Build Signals

A configured lit run should report this directory unsupported when `native` is absent or `lldb` cannot be found. When supported, only `.test` files are collected.
