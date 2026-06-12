# Research: sources/llvm-project/lldb/test/Shell/Minidump/lit.local.cfg

## Purpose
Local lit configuration for minidump shell tests, gating the directory on minidump/core-file support exposed by the LLDB test configuration. It is part of the LLDB shell-test corpus and has 1 source line(s), so its value is in preserving a precise debugger scenario rather than implementing reusable product logic.

## Important APIs/Data Structures
Uses lit's `config`/`llvm_config` Python configuration surface for local feature gating and substitutions.

## Control Flow
The file is passive input; the surrounding lit test consumes it in a single command-sourcing or fixture-loading step.

## Dependencies
No external runtime dependency is encoded in this standalone fixture beyond the surrounding LLDB lit test harness.

## Integration Points
Integrates with LLDB ProcessMinidump/core-file loading, register contexts, module lists, memory-region queries, and unwind paths.

## Risks
Minidump fixtures are intentionally synthetic; malformed stream relationships may test an edge case but can also become stale as loader validation tightens.

## Test and Build Signals
No direct `RUN` line is present; validation is indirect through tests that include or build this fixture.
