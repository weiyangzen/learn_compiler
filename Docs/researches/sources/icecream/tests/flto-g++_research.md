# Research: sources/icecream/tests/flto-g++

## Purpose
`flto-g++` is a fake compiler wrapper used by the LTO concurrency test. It fails if two jobs overlap in time, proving whether the surrounding build system serializes the sensitive path.

## Important APIs/Data Structures
- Shared sentinel file `./flto_lockfile`.
- Sleep durations: `2` seconds normally and explicit error text on overlap.

## Control Flow
- The script exits with failure if `flto_lockfile` already exists.
- Otherwise it creates the lockfile, sleeps, removes the lockfile, and exits `0`.

## Dependencies
- `/bin/sh`, `sleep`, `touch`, `rm`.
- `Makefile.flto`, which invokes it as `$(CXX)`.

## Integration Points
- Directly paired with `tests/Makefile.flto`.

## Risks
- Timing-based tests can become flaky on slow or heavily loaded systems.
- The script assumes its working directory is where `flto_lockfile` should live.

## Test/Build Signals
- A nonzero exit and stderr message `flto-g++ found a lock file` indicate parallel execution occurred.
