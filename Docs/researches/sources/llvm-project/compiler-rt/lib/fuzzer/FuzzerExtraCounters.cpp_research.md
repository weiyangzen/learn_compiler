# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerExtraCounters.cpp

## Purpose
This file implements extra coverage-counter access for ELF-like libFuzzer platforms. It exposes the linker-defined `__libfuzzer_extra_counters` section range and clears it between runs.

## Important APIs and Data Structures
The implemented APIs are `ExtraCountersBegin()`, `ExtraCountersEnd()`, and `ClearExtraCounters()`. The section bounds are weak external bytes named `__start___libfuzzer_extra_counters` and `__stop___libfuzzer_extra_counters`.

## Control Flow
`ExtraCountersBegin` and `ExtraCountersEnd` return addresses of the start/stop linker symbols. `ClearExtraCounters` casts the range to `uintptr_t *` and writes zero word-by-word with an inline assembly memory barrier to prevent unwanted optimization or sanitizer instrumentation.

## Dependencies
The code is enabled for Linux, NetBSD, FreeBSD, Fuchsia, and Emscripten via `FuzzerPlatform.h`. It depends on weak section-bound symbols supplied by the linker and on `ATTRIBUTE_NO_SANITIZE_ALL`.

## Integration Points
`FuzzerDefs.h` declares these APIs, and tracing/coverage code can treat user-defined extra counters as another signal source. User code may place bytes into the named section to participate in libFuzzer coverage feedback.

## Risks
The manual clear assumes the section range is suitably aligned and sized for `uintptr_t` iteration. Weak missing section symbols and platform linker behavior must match compiler-rt expectations. Instrumenting the clear routine would corrupt the very counters it resets, hence the no-sanitize attribute.

## Test and Build Signals
Signals include successful ELF-platform linking with or without user extra counters, counters being observed and reset between iterations, and no sanitizer reports originating from `ClearExtraCounters`.
