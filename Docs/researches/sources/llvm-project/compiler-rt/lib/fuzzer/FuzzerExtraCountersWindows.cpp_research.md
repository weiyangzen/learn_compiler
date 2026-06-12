# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerExtraCountersWindows.cpp

## Purpose
This file implements libFuzzer extra coverage counters on Windows by using ordered COFF data sections to bracket user-supplied counter storage.

## Important APIs and Data Structures
It defines start and stop markers in `.data$__libfuzzer_extra_countaaa` and `.data$__libfuzzer_extra_countzzz`. `ExtraCountersBegin()` returns just after the aligned start marker, `ExtraCountersEnd()` returns the stop marker address, and `ClearExtraCounters()` calls `SecureZeroMemory` over the range.

## Control Flow
Section names are chosen so the start marker sorts before `.data$__libfuzzer_extra_counters` and the stop marker sorts after it. Runtime range functions compute the usable counter span from those markers, and clear zeroes the span without sanitizer instrumentation.

## Dependencies
The implementation is guarded by `LIBFUZZER_WINDOWS`. It depends on `FuzzerPlatform.h`, `<windows.h>`, MSVC/COFF `#pragma section`, `__declspec(allocate)`, alignment attributes, and `SecureZeroMemory`.

## Integration Points
Windows user code can allocate counter arrays in `.data$__libfuzzer_extra_counters`; common libFuzzer coverage code sees them through the same `ExtraCountersBegin/End` API used on other platforms.

## Risks
Correctness depends on section-name lexical ordering and marker alignment. Padding between markers and user counters would skew the range, which is why the start marker is a 16-byte aligned array and the stop marker is 1-byte aligned. Misnamed user sections will not be included.

## Test and Build Signals
Signals include successful Windows linking, begin/end bracketing user counters, `ClearExtraCounters` zeroing the exact range, and no crashes when no user counter section is present.
