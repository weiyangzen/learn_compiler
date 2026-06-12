# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjCPlusPlus/ObjCPlusPlusLanguage.cpp

## Purpose
Implements LLDB's Objective-C++ language plugin registration and small language-specific behaviors.

## Important APIs and Data Structures
The file defines `LLDB_PLUGIN_DEFINE(ObjCPlusPlusLanguage)`, implements plugin `Initialize`, `Terminate`, and `CreateInstance`, overrides `IsSourceFile`, and maps string booleans with `GetBooleanFromString`.

## Control flow
`Initialize` registers `objcplusplus` with `PluginManager` as the "Objective-C++ Language" plugin. `CreateInstance` returns an `ObjCPlusPlusLanguage` only for `eLanguageTypeObjC_plus_plus`. Source-file classification checks `.h` and `.mm` suffixes case-insensitively. Boolean conversion accepts both C++ spellings (`true`, `false`) and Objective-C spellings (`YES`, `NO`).

## Dependencies
The implementation depends on `PluginManager`, `ConstString`, LLVM `StringSwitch`, and LLDB's `Language` plugin infrastructure.

## Integration points
This plugin bridges Objective-C and C++ language conventions for expression parsing and source classification. Its instance name, nil string, entry point, and plugin name are declared in the header and used by LLDB's language registry.

## Risks
`.h` is accepted for Objective-C++ even though headers are ambiguous across C, C++, Objective-C, and Objective-C++; ordering with other language plugins can affect classification. Boolean parsing is case-sensitive except for the exact listed spellings.

## Test/Build Signals
Build the Objective-C++ language plugin and test language creation for `eLanguageTypeObjC_plus_plus`, `.mm` and `.h` source matching, and conversion of `true`, `false`, `YES`, and `NO`.
