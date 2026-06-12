# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stacktrace_libcdep.cpp

## Purpose
This file connects raw stack traces to symbolization and printable text. It implements `StackTrace::Print*`, the higher-level unwind chooser, and the exported C interfaces for PC/global symbolization.

## Important APIs/Data Structures
`StackTraceTextPrinter` is the central helper, using `ProcessAddressFrames` and `ExtendDedupToken`. Public methods include `StackTrace::Print`, `PrintTo`, `BufferedStackTrace::Unwind(...)`, `GetModuleAndOffsetForPc`, and the C exports `__sanitizer_symbolize_pc`, `__sanitizer_symbolize_global`, and `__sanitizer_get_module_and_offset_for_pc`.

## Control Flow
Printing creates a `StackTraceTextPrinter`, optionally symbolizing each return PC after converting it to the previous instruction address, appends formatted frames, adds a trailing blank line, and optionally emits a dedup token. The unwind wrapper first enforces the caller's fast/slow unwind expectation, tries slow unwind when allowed, and falls back to `UnwindFast` if the slow path is unavailable or too shallow.

## Dependencies
It depends on `sanitizer_symbolizer.h`, `sanitizer_stacktrace_printer.h`, placement-new/common helpers, and `common_flags()` for formatting and dedup configuration. Symbolization success ultimately depends on the module list and symbolizer tool chain.

## Integration Points
This is the bridge from captured traces to user-facing reports and external sanitizer interfaces. Other runtimes and tools can call the C exports directly to symbolize arbitrary PCs or globals.

## Risks
The file assumes the previous-instruction adjustment is the right interpretation for all return PCs in stored traces; getting that wrong shifts symbols by one call site. Dedup tokens only include the first configured number of function names, so they are useful heuristics rather than stable unique identifiers.

## Test/Build Signals
Useful tests cover formatting variants, empty stacks, inline-frame expansion, dedup-token output, and slow-to-fast unwind fallback. External API tests should also exercise the exported `__sanitizer_symbolize_*` entry points with fixed-size buffers.
