# Research: sources/llvm-project/lldb/test/Shell/RPC/Generator/lit.local.cfg

## Purpose
This lit local configuration scopes test execution for the directory `sources/llvm-project/lldb/test/Shell/RPC/Generator`. Its contents are minimal but important because lit reads it before discovering or running the sibling shell tests.

## Important APIs/Data Structures
- Configuration statements: `# All tests for the tool need lldb-rpc-gen to be built.; if not config.lldb_has_lldbrpc:; config.unsupported = True`.
- The file uses lit/Python configuration objects such as `config` and feature sets rather than defining LLDB runtime APIs.

## Control Flow
- Lit imports this file during test discovery; any assignments or feature mutations immediately affect all tests in the directory.
- There is no runtime branch in the tested program, only configuration-time filtering or environment setup.

## Dependencies
- LLVM lit configuration loader
- The sibling LLDB shell tests in the same directory tree

## Integration Points
- Integrates with the LLDB test suite by declaring whether tests in this directory are available for the active target/platform.
- Small changes can enable, disable, or alter many sibling tests at once.

## Risks
- A one-line configuration file is easy to overlook, but an incorrect feature gate can create false skips or unsupported failures.
- Because this file applies by directory, unrelated tests may be affected by edits here.

## Test and Build Signals
- Run a representative sibling test with lit and confirm the local configuration is honored.
- There are no `RUN` or `CHECK` lines in this configuration file itself.
