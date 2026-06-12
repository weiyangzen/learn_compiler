# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Property.h

## Purpose
Defines the named property wrapper and static property-definition records used by LLDB settings.

## Important APIs/Data Structures
`PropertyDefinition` describes a setting name, `OptionValue::Type`, global flag, default integer/string values, enum values, and description. `PropertyCollectionDefinition` groups definitions with an expected path. `Property` stores name, description, `OptionValueSP`, global/local status, and supports dump, qualified-name dump, description dump, value replacement, validity checks, and value-changed callbacks.

## Control Flow
Property collections construct `Property` objects from definitions or dynamic values. Dump/help paths read metadata and delegate value rendering to the contained `OptionValue`; mutation paths replace or update the stored value.

## Dependencies
Depends on `OptionValue.h`, `Flags`, `Stream`, LLDB defines/private types, and standard optional/string support.

## Integration Points
Used by `OptionValueProperties` and the settings system to bind human-readable setting metadata to polymorphic option values.

## Risks
Definition defaults must match the declared `OptionValue::Type`; mismatches can fail at construction or later typed retrieval. The `global` flag naming is subtle and affects local copy behavior. Replacing values can drop callbacks if callers do not reinstall them.

## Test/Build Signals
Build signals are settings tables compiling against `PropertyDefinition`. Runtime signals are `settings list/show/set` output, property help text, and callback-driven setting updates.
