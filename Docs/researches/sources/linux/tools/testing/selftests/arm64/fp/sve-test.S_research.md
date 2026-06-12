# Research: sources/linux/tools/testing/selftests/arm64/fp/sve-test.S

## Purpose
Standalone SVE/streaming-SVE context-switch test. It continuously writes deterministic patterns to Z registers, predicate registers, and FFR where applicable, then verifies that signal handling and scheduling preserve them.

## Important APIs/Data Structures
Defines accessor functions for 32 Z registers and 16 P registers, shadow storage `zref`, `pref`, `ffrref`, and `scratch`, plus pattern/setup/check helpers. `SSVE` conditional assembly disables FFR handling for streaming SVE. It uses `sme-inst.h` for streaming-mode support.

## Control Flow
The `_start` routine configures signal handlers, enters the relevant vector mode, initializes all register shadows, and loops checking current register contents against shadow memory. Signal handlers perturb live vector state and rely on signal return to restore the interrupted context.

## Dependencies
Depends on `assembler.h`, `asm-offsets.h`, `sme-inst.h`, raw Linux syscalls, and SVE hardware support. A streaming-SVE variant is likely produced by build rules outside this file using preprocessor defines.

## Integration Points
Run by `sve-stress` and by `fp-stress` as `sve-test` or `ssve-test` depending on mode. It provides long-running pressure for vector-state save/restore.

## Risks
Incorrect VL assumptions, stale signal-frame offsets, or missing feature guards can cause traps. The program is intended to run indefinitely, so callers must terminate it.

## Test/Build Signals
Assembler build success is required. Runtime corruption branches to an abort path; healthy execution emits startup output and remains alive until signaled.
