# Research: sources/llvm-project/compiler-rt/lib/asan/README.txt

## Purpose

`README.txt` gives the high-level purpose, directory layout, dependencies, and test entry point for the AddressSanitizer runtime source directory.

## Important APIs/Data Structures

The file is documentation rather than code. It identifies `asan_*.{cc,h}` as runtime sources, `scripts/*` as helper scripts, `tests/*` as unit tests, and names `lib/interception`, `lib/sanitizer_common`, and embedded `lib/lsan/lsan_common.{cc,h}` as required supporting libraries.

## Control Flow

There is no runtime control flow. The documented build flow is CMake-only, with ASan tests run from the root CMake build tree using `make check-asan`.

## Dependencies

The README depends on the repository layout and on CMake as the supported ASan build system.

## Integration Points

It orients maintainers working in `lib/asan` and points to the external AddressSanitizer build instructions for more detail.

## Risks

Documentation can drift from the actual CMake file, source names, or test command. The linked wiki may change independently of this repository.

## Test/Build Signals

The main signal is that CMake can build ASan and `make check-asan` remains a valid test target. Directory references should match actual source, scripts, and tests.
