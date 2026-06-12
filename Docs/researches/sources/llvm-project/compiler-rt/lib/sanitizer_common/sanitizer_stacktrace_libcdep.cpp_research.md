# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stacktrace_libcdep.cpp

## Purpose
Implements stack trace printing, symbolization-facing C interfaces, module lookup, and fast/slow unwind selection that depends on libc/runtime services.

## Important APIs/Data Structures
- `StackTraceTextPrinter` coordinates symbolization and formatted rendering per frame.
- `StackTrace::PrintTo`, `Print`, and buffer-based `PrintTo` produce report text.
- `BufferedStackTrace::Unwind` chooses slow unwinding first when requested and available, with fast fallback.
- C exports include `__sanitizer_symbolize_pc`, `__sanitizer_symbolize_global`, and `__sanitizer_get_module_and_offset_for_pc`.

## Control Flow
Printing adjusts each return PC to the previous instruction, obtains symbolized frames when the selected format needs them, renders through `StackTracePrinter`, and optionally appends a dedup token. Unwind honors max-depth shortcuts, tries slow unwind if requested, and falls back to fast unwind if the slow result is too shallow. C APIs wrap this logic for external callers.

## Dependencies
Depends on common flags, placement new, stacktrace printer, symbolizer, and runtime unwind implementations.

## Integration Points
All sanitizer reports eventually use this path for backtraces. Public sanitizer interface functions expose symbolization to instrumented programs and tests.

## Risks
The printer assumes symbolizer calls succeed in `CHECK(printer.ProcessAddressFrames(pc))` for normal stack printing. Dedup token quality depends on function symbolization. Slow unwind fallback behavior can hide missing unwind tables.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Tests should cover custom stack formats, buffer truncation return values, dedup tokens, global symbolization, and module-offset lookup.
