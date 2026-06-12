# Research: sources/llvm-project/.github/workflows/libc-fullbuild-tests.yml

## Purpose
Runs full LLVM-libc precommit build/test configurations.

## Important APIs/data structures
Single `build` job with a strategy matrix over libc fullbuild configurations and runner settings.

## Control flow
The job sets up ccache, derives reusable CMake strings, configures full libc builds, builds selected targets, and runs tests.

## Dependencies
Depends on CMake, Ninja, ccache-action, compiler toolchains, and libc build options encoded in the matrix.

## Integration points
Provides broad libc regression coverage beyond overlay-only checks.

## Risks
Full builds are expensive and matrix option drift can leave configurations untested or overly slow.

## Test/build signals
Configure, build, and test steps across the matrix are the signals.
