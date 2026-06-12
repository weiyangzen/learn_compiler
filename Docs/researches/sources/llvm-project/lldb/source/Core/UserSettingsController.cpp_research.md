# Research: sources/llvm-project/lldb/source/Core/UserSettingsController.cpp

## Purpose

`UserSettingsController.cpp` implements the `Properties` wrapper around `OptionValueProperties`. It centralizes getting, setting, dumping, searching, and classifying debugger/user settings.

## Important APIs and Data Structures

- `Properties` owns an `OptionValuePropertiesSP` collection.
- `GetPropertyValue()` and `SetPropertyValue()` forward subvalue access and mutation.
- `DumpAllPropertyValues()`, `DumpAllDescriptions()`, and `DumpPropertyValue()` provide text or JSON output.
- `Apropos()` searches settings and paths.
- `GetExperimentalSettingsName()` returns the top-level `experimental` namespace, and `IsSettingExperimental()` tests whether a setting path belongs to it.

## Control Flow

Most methods directly delegate to the underlying property collection with the supplied `ExecutionContext`, stream, dump mask, or interpreter. JSON dumping calls `ToJSON()` and pretty-prints through `llvm::formatv`. Experimental setting detection splits the path at the first dot and compares the top-level segment with `experimental`.

## Dependencies

The file depends on `OptionValueProperties`, `Status`, `Stream`, `CommandInterpreter`, `ExecutionContext`, `Property`, and LLVM string utilities.

## Integration Points

The command interpreter and settings commands use `Properties` to expose LLDB settings. The experimental namespace helper is shared by setting-policy code that treats experimental options specially.

## Risks

Methods assume `m_collection_sp` is valid; a default-constructed `Properties` used before assignment would dereference null. JSON and text dump behavior is delegated to `OptionValueProperties`, so output compatibility depends on that class. Experimental detection only checks the first path segment, not aliases or nested metadata.

## Test/Build Signals

Build signals include interpreter and settings command compilation. Runtime signals include `settings show`, `settings set`, JSON settings output, property description dumps, apropos search results, and correct classification of `experimental.*` paths.
