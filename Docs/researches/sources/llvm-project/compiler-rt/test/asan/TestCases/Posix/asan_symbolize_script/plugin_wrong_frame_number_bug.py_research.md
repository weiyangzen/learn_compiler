# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/asan_symbolize_script/plugin_wrong_frame_number_bug.py

## Purpose
This POSIX AddressSanitizer test exercises `plugin_wrong_frame_number_bug.py` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `FailOncePlugin`, `__init__`, `filter_binary_path`.

## Control Flow
Execution enters `FailOncePlugin`, `__init__`, `filter_binary_path`.

## Dependencies
Python dependencies/imports include `logging`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with ASan symbolization and log processing, POSIX ASan runtime behavior.

## Risks
Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level.

## Test/Build Signals
Build/test signal is successful lit execution without additional FileCheck assertions.
