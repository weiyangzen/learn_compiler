# Research: sources/icecream/services/pipes.h

## Purpose
`pipes.h` exposes the single helper for creating a high-capacity pipe-like IPC channel.

## Important APIs/Data Structures
- `create_large_pipe(int pipefd[2])` mirrors the `pipe()` signature closely enough for callers to swap it in.

## Control Flow
- The header itself has no runtime behavior.

## Dependencies
- None beyond the implementation in `pipes.cpp`.

## Integration Points
- Process-launch and data-transfer code can depend on this declaration while remaining agnostic to whether the implementation uses `pipe()` or `socketpair()`.

## Risks
- The abstraction hides transport differences, so callers must only assume generic file-descriptor semantics.

## Test/Build Signals
- The signal here is successful linkage with `pipes.cpp`; there are no listed direct tests.
