# Research: sources/llvm-project/lldb/source/Target/LanguageRuntime.cpp

## Purpose
Implements language-runtime plugin discovery plus exception-breakpoint infrastructure that defers actual filter/resolver behavior until a process runtime is available.

## Important APIs/data structures
`ExceptionSearchFilter` wraps a runtime-provided filter and refreshes it when the process runtime changes. Internal `ExceptionBreakpointResolver` wraps a runtime-provided resolver. `LanguageRuntime` derives from `Runtime` and exposes plugin hooks, exception breakpoint creation, runtime unwind plans, and command initialization.

## Control flow
Filters and resolvers call `UpdateModuleListIfNeeded` or `SetActualResolver` before delegating. They compare cached `LanguageRuntime *` against the current process runtime and recreate delegate objects when needed. `CreateExceptionBreakpoint` builds a target breakpoint with the wrapper resolver/filter, installs optional preconditions, and marks internal breakpoints as `"exception"`. Runtime unwind-plan lookup iterates supported languages and returns the first runtime plan.

## Dependencies
Uses `PluginManager`, breakpoints, search filters, command interpreter, `Target`, `Process`, `Language`, `UnwindPlan`, and `RegisterContext`.

## Integration points
Exception breakpoints, language-specific unwind behavior, and runtime commands all flow through this file.

## Risks
Serialization/copy helpers are mostly stubs. Resolver/filter refresh is process-dependent, so breakpoints created before launch rely on later runtime discovery. The source contains misspelled local variables (`refreash_filter/resolver`) but behavior is unaffected.

## Test/build signals
Signals include exception breakpoint tests, runtime plugin discovery tests, language-runtime unwind tests, and command registration tests.
