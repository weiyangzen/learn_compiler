# Research: sources/llvm-project/lldb/source/Interpreter/Property.cpp

## Purpose
Implements `Property`, the metadata/value wrapper for LLDB settings. It constructs concrete `OptionValue` objects from `PropertyDefinition`, dumps settings and descriptions, formats qualified names, and forwards value-change callbacks.

## Important APIs and Data Structures
- `PropertyDefinition` supplies name, description, type, global flag, defaults, enum values, and string option flags.
- `m_value_sp` owns the concrete `OptionValue` subclass.
- `Dump`, `DumpDescription`, and `DumpQualifiedName` integrate metadata with value rendering.

## Control Flow
The definition constructor switches on `OptionValue::Type` and creates the matching concrete option value, interpreting default fields differently per type. Enum defaults can be specified by string and then reset as the default. File specs may be resolved immediately. Dumping handles command output, descriptions, transparent property containers, and qualified setting names.

## Dependencies
Uses `UserSettingsController`, `CommandInterpreter`, `OptionArgParser`, `OptionValues`, `Language`, `FileSystem`, and LLDB stream/status utilities.

## Integration Points
`OptionValueProperties` creates and stores `Property` objects for settings trees. Command help and `settings list/show/set` display paths flow through this metadata layer.

## Risks
In the `eTypeLanguage` branch, the result of `Language::GetLanguageTypeFromString` is called but not assigned to `new_lang`, so string language defaults appear to stay `eLanguageTypeUnknown`; this should be verified before any behavioral change. Several numeric default parses have FIXME comments for weak error handling. Misinterpreting `default_uint_value` by type can produce incorrect defaults.

## Test/Build Signals
Tests should construct properties for every `OptionValue::Type`, verify defaults from string and integer definitions, check qualified-name output, description formatting, callbacks, and specifically cover language string defaults.
