# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerUtil.h

## Purpose
Declares shared libFuzzer utility functions and platform abstraction points.

## Important APIs and Data Structures
Declares printing, ASCII, base64, symbolization, memory profiling, CPU count, signal setup, sleep, PID/RSS, command execution, thread naming, process pipes, memory search, argument cloning, output discard, disassembly/search command builders, hashing, `Log`, page rounding, and `HostToLE`.

## Control Flow
Most functions are implemented in `FuzzerUtil.cpp` or platform-specific utility files. Inline helpers split strings, round addresses to page boundaries, compute integer log2, and adapt host endianness.

## Dependencies
Depends on builtins, command, and definition headers. Platform-specific implementations are selected by `FuzzerPlatform.h` in separate files.

## Integration Points
This is a high-traffic internal utility header for fuzzing loop diagnostics, merge command execution, trace PC feature mapping, platform signal setup, and mutation helpers.

## Risks
Declarations here form an internal ABI across many translation units. Signature changes have wide blast radius. Inline endian/page helpers must stay consistent with platform implementations.

## Test and Build Signals
Full libFuzzer build catches cross-platform implementation coverage. Unit tests should exercise declared utilities that have portable semantics.
