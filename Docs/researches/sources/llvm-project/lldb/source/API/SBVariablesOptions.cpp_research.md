# Research: sources/llvm-project/lldb/source/API/SBVariablesOptions.cpp

## Purpose

`SBVariablesOptions.cpp` implements the public options object used when retrieving frame variables. It records which variable classes to include, whether values must be in scope, whether synthetic/runtime support values are included, and which dynamic-value policy to apply.

## Important APIs and Data Structures

- `VariablesOptionsImpl` stores compact bitfields for arguments, locals, statics, synthetic values, in-scope-only filtering, and runtime support values.
- `m_include_recognized_arguments` is a `LazyBool` that can either override or defer to the target setting.
- `m_use_dynamic` stores `lldb::DynamicValueType`.
- Public methods include `Get/SetIncludeArguments`, `Get/SetIncludeRecognizedArguments`, `Get/SetIncludeLocals`, `Get/SetIncludeStatics`, `Get/SetIncludeSynthetic`, `Get/SetInScopeOnly`, `Get/SetIncludeRuntimeSupportValues`, and `Get/SetUseDynamic`.

## Control Flow

Construction creates a fresh implementation with defaults disabled and no dynamic values. Copy construction and assignment clone the implementation. Each public getter/setter delegates directly to `VariablesOptionsImpl`. `GetIncludeRecognizedArguments()` is the only contextual getter: when the lazy value is still calculate, it asks the supplied `SBTarget` for `GetDisplayRecognizedArguments()`.

## Dependencies

The file depends on `SBVariablesOptions`, `SBTarget`, `Target`, LLDB `LazyBool`, `DynamicValueType`, and API instrumentation.

## Integration Points

Frame and thread variable APIs consume this object to configure variable enumeration. The target integration point allows API clients to inherit the debugger setting for recognized arguments unless they explicitly override it.

## Risks

All public getters assume `m_opaque_up` is non-null; invalidating the object through private `SetOptions(nullptr)` would make later calls unsafe. The lazy recognized-arguments behavior depends on passing a meaningful target; without one, it falls back to false. Defaults are conservative, so clients must explicitly opt in to most variable categories.

## Test/Build Signals

Build signals include successful API compilation with `SBTarget` and `Target`. Runtime signals include option copy/assignment tests, default value checks, each setter/getter round trip, recognized-argument fallback to target settings, and frame variable retrieval respecting these flags.
