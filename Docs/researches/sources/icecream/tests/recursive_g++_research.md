# Research: sources/icecream/tests/recursive_g++

## Purpose
This wrapper is the GCC/G++ counterpart to `recursive_clang++`, forcing `icecc` to invoke itself indirectly.

## Important APIs/Data Structures
- Single `exec icecc g++ "$@"` command.

## Control Flow
- The script immediately replaces itself with a new `icecc g++` process.

## Dependencies
- `/bin/sh`.
- `icecc` and `g++` available on `PATH`.

## Integration Points
- Exercises recursion-protection logic in the main wrapper path.

## Risks
- Infinite recursion is possible if the wrapper’s self-detection fails.

## Test/Build Signals
- The expected signal is a controlled recursion error rather than a hang.
