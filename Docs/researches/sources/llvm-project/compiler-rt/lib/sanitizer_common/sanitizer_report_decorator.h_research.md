# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_report_decorator.h

## Purpose
Declares color/style decoration helpers for sanitizer reports.

## Important APIs/Data Structures
- `SanitizerCommonDecorator` returns string fragments for warnings, errors, memory ranges, locations, functions, modules, and names.
- It derives behavior from `SanitizerCommonDecorator` implementation in shared reporting/decorator infrastructure.

## Control Flow
Callers request specific style methods while composing diagnostics. The methods return decoration tokens that are empty or color codes depending on report configuration.

## Dependencies
Depends on sanitizer common reporting support and the platform's terminal color configuration through surrounding sanitizer_common implementation.

## Integration Points
Stacktrace printers, error reporters, and sanitizer-specific diagnostics use decorators to keep visual report formatting consistent.

## Risks
Report rendering must remain safe in crash contexts. Decoration strings should not affect parsing of machine-readable logs unless explicitly enabled.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Report-format tests should verify colored and non-colored output modes and ensure decorators do not introduce unexpected text in symbolized stacks.
