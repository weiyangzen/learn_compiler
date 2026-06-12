# Research: sources/llvm-project/lldb/include/lldb/API/SBExpressionOptions.h

## Purpose
`SBExpressionOptions` collects user-visible controls for expression evaluation. It lets clients configure dynamic value fetching, breakpoint handling, thread behavior, timeouts, language, JIT, persistent results, fix-its, and language-specific options before evaluating expressions through frames, values, or targets.

## Important APIs/Data Structures
The main API is a set of getters/setters: `SetTimeoutInMicroSeconds`, `SetOneThreadTimeoutInMicroSeconds`, `SetTryAllThreads`, `SetStopOthers`, `SetTrapExceptions`, `SetLanguage`, `SetAllowJIT`, `SetPrefix`, `SetAutoApplyFixIts`, and boolean language option helpers. The private state is a `std::unique_ptr<lldb_private::EvaluateExpressionOptions>`.

## Control Flow
Callers construct options, mutate settings, then pass the object to `SBFrame`, `SBValue`, or `SBTarget` expression APIs. Protected `get()`/`ref()` give those friends access to the underlying evaluator options.

## Dependencies
Includes `SBDefines.h` and `SBLanguages.h`; uses `SBError`, `LanguageType`, `SBSourceLanguageName`, `DynamicValueType`, and optional non-SWIG cancellation callbacks.

## Integration Points
Friends are `SBFrame`, `SBValue`, and `SBTarget`, matching all public expression entry points in this subset.

## Risks
Timeout interactions are easy to misconfigure: the one-thread timeout cannot exceed the overall expression timeout. Defaults such as JIT allowance, persistent result suppression, and stop-on-fork affect target execution semantics.

## Test/Build Signals
Tests should validate option round-trips, expression APIs honoring timeout/thread settings, SWIG exclusion for callbacks, and error reporting for unknown language option names.
