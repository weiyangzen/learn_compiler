# Research: sources/icecream/tests/recursive_clang++

## Purpose
This wrapper intentionally reinvokes `icecc`, creating an indirect recursion scenario for Clang++.

## Important APIs/Data Structures
- Single `exec icecc clang++ "$@"` command.

## Control Flow
- The script replaces itself with `icecc clang++ ...`, ensuring the request re-enters the wrapper layer.

## Dependencies
- `/bin/sh`.
- `icecc` and `clang++` on `PATH`.

## Integration Points
- Used to verify recursion detection, likely in conjunction with the `EXIT_RECURSION` code from `exitcode.h`.

## Risks
- Without recursion guards in the main wrapper, this pattern would loop indefinitely.

## Test/Build Signals
- Correct behavior is that the higher-level wrapper detects recursion rather than recursing forever.
