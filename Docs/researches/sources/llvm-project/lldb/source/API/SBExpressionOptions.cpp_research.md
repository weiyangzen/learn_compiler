# Research: sources/llvm-project/lldb/source/API/SBExpressionOptions.cpp

## Purpose
`SBExpressionOptions.cpp` implements public expression-evaluation configuration. It controls result coercion, dynamic values, timeouts, thread behavior, language, debug info, persistent results, fix-its, JIT, and language-specific options.

## Important APIs/Data Structures
The class owns `EvaluateExpressionOptions` in `m_opaque_up`. APIs map directly to private option fields: coerce-to-id, unwind-on-error, ignore breakpoints, fetch dynamic value, timeout and one-thread timeout, try-all-threads, stop-others, trap exceptions, stop-on-fork, language by enum or source-language name, cancel callback, generate debug info, suppress persistent result, prefix, auto-apply fix-its, retries, top-level, allow JIT, and boolean language options.

## Control Flow
Most methods are direct getters/setters. Language-name setup converts `SBSourceLanguageName` to private language settings. Boolean language options return or set typed option values and report invalid option names through `SBError`.

## Dependencies
Dependencies include `EvaluateExpressionOptions`, language enums, `SBError`, instrumentation, and expression/type-system option support.

## Integration Points
`SBExpressionOptions` is passed to frame/target expression evaluation APIs. It controls how the expression parser, execution engine, thread plan, and language plugins run user expressions.

## Risks
Timeout/thread options can materially change process execution behavior. JIT and top-level options have platform and language constraints. Language-specific boolean options depend on plugin-defined names and can fail at runtime.

## Test/Build Signals
Tests should cover every option round trip, copy/assignment, language enum/name conversion, cancel callback invocation, invalid language option names, and expression-evaluation behavior for timeout/thread/JIT choices.
