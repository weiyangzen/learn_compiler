# Research: sources/llvm-project/lldb/source/Target/InstrumentationRuntime.cpp

## Purpose
Provides common instrumentation-runtime discovery and activation behavior for sanitizer-like runtime plugins.

## Important APIs/data structures
Static `ModulesDidLoad` populates an `InstrumentationRuntimeCollection` keyed by runtime type. The instance `ModulesDidLoad` scans loaded modules against the runtime library pattern, executable matching policy, and plugin validation.

## Control flow
Process-level module load handling creates runtime instances for each registered callback if absent. Instance-level handling exits if already active, activates immediately if a runtime module is already set, otherwise scans modules and activates the first valid runtime module. Failed activation clears the cached module.

## Dependencies
Uses `PluginManager`, `ModuleList`, `Module`, `Process`, `RegularExpression`, and runtime plugin virtual methods.

## Integration points
Instrumentation runtime plugins supply type callbacks, creation callbacks, module patterns, validation, activation, and extended stop-info handling.

## Risks
Activation is first-match and depends on file names or executable fallback. A failed activation intentionally avoids caching the module, allowing future load events to retry.

## Test/build signals
Signals include sanitizer runtime load tests, module-load activation tests, and extended stop-info/backtrace integration tests.
