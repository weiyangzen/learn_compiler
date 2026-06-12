# Research: sources/llvm-project/lldb/include/lldb/Core/UserSettingsController.h

## Purpose
Defines `Properties`, LLDB's typed wrapper around option-value property collections used for debugger/user settings.

## Important APIs/Data Structures
`Properties` owns an `lldb::OptionValuePropertiesSP`, exposes `GetValueProperties`, static experimental-setting helpers, and templated get/set helpers for property indexes with optional `ExecutionContext`.

## Control Flow
Subclasses or settings owners initialize the property collection. Command interpreters and settings code access properties by index, with templated helpers delegating to `OptionValueProperties`.

## Dependencies
Uses `OptionValueProperties`, `Property`, `ExecutionContext`, `CommandInterpreter`, `Stream`, and LLVM `StringRef`.

## Integration Points
Debugger, target, platform, and plugin settings can expose properties through this common controller pattern.

## Risks
Property indexes are an implicit ABI between enum definitions and property arrays. Experimental-setting naming must stay synchronized with command help and option metadata.

## Test/Build Signals
Build signals are template instantiation with supported option value types. Tests should validate get/set by index, context-sensitive values, and experimental-setting classification.
