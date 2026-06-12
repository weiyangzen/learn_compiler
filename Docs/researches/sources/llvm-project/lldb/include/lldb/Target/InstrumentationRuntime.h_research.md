# Research: sources/llvm-project/lldb/include/lldb/Target/InstrumentationRuntime.h

## Purpose
`InstrumentationRuntime.h` defines the plugin base for sanitizer/instrumentation runtimes loaded into an inferior process. It detects runtime modules, activates runtime breakpoints, and exposes extended stop backtraces.

## Important APIs/Data Structures
`InstrumentationRuntimeCollection` maps `lldb::InstrumentationRuntimeType` to runtime shared pointers. `InstrumentationRuntime` derives from `enable_shared_from_this` and `PluginInterface`. It stores a weak process pointer, runtime module, breakpoint id, and active flag.

Protected hooks include `GetPatternForRuntimeLibrary`, `CheckIfRuntimeIsValid`, `Activate`, and `MatchAllModules`. Public APIs include static and instance `ModulesDidLoad`, `IsActive`, and `GetBacktracesFromExtendedStopInfo`.

## Control Flow
When modules load, `ModulesDidLoad` scans candidate modules. A module name can be filtered by a runtime-library regex unless `MatchAllModules` requests validation of every module. When a valid runtime module is found, the plugin stores it, registers/activates runtime breakpoints, and marks itself active.

## Dependencies
The header depends on `PluginInterface`, `StructuredData`, LLDB forward/private/type declarations, and standard `map`/`vector`.

## Integration Points
Instrumentation runtimes integrate with process module-load notifications, breakpoint registration, stop information, and thread collection reconstruction from structured runtime data.

## Risks
Runtime matching must avoid activating on wrong libraries. A weak process pointer can expire. Activation should be idempotent because repeated module-load notifications may occur. `MatchAllModules` can increase module-scan cost.

## Test/Build Signals
Tests should cover runtime module detection, active-state transitions, breakpoint id storage, all-module matching behavior, and extended stop-info backtrace extraction for concrete runtime plugins.
