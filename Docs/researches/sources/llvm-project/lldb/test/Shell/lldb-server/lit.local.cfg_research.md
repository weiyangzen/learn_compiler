# Research: sources/llvm-project/lldb/test/Shell/lldb-server/lit.local.cfg

## Purpose

`lit.local.cfg` marks the `lldb/test/Shell/lldb-server` subtree unsupported unless the build has an `lldb-server` executable available. It prevents server-specific shell tests from running in configurations that cannot satisfy their main tool dependency.

## Important APIs and Data Structures

- `config.have_lldb_server` is the CMake/site-configuration boolean that reports whether `lldb-server` exists for the current build.
- `config.unsupported` is lit's local-suite flag for excluding a directory from execution.

## Control Flow

The file performs a single guard. If `config.have_lldb_server` is false, it sets `config.unsupported = True`. Otherwise it leaves the parent shell suite configuration intact and permits the tests in the directory to run.

## Dependencies

This file depends on the parent `lldb-shell` configuration and the generated LLDB lit site configuration that defines `have_lldb_server`. It also assumes parent substitutions and features have already been installed by `test/Shell/lit.cfg.py`.

## Integration Points

The configuration applies only to the `lldb-server` shell test subdirectory. It integrates with the top-level tools CMake logic that conditionally builds `lldb-server` through `LLDB_CAN_USE_LLDB_SERVER`.

## Risks

The guard is intentionally coarse. If `have_lldb_server` is inaccurate, the directory can either be skipped despite a usable server or run despite a missing one. Because it does not add a feature and only marks the directory unsupported, individual tests cannot refine behavior further from this file.

## Test and Build Signals

The expected signal is that `llvm-lit` reports the directory unsupported when `lldb-server` was not built. In builds with `lldb-server`, tests should be discovered normally and use the substitutions and features from the parent shell suite.
