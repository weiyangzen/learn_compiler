# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LanguageCPlusPlusProperties.td

## Purpose
Defines the LLDB settings metadata for C++ language-specific display properties.

## Important APIs/data structures
Declares FunctionNameFormat as a global FormatEntity property under Definition language_cplusplus and path plugin.cplusplus.display. The default string composes return type, scope, ANSI-highlighted basename, template arguments, formatted arguments, qualifiers, suffix, and trailing return text.

## Control flow
TableGen consumes this file at build time; there is no runtime control flow here. The property becomes generated settings infrastructure used by the C++ language plugin.

## Dependencies
Includes lldb/Core/PropertiesBase.td and depends on LLDB TableGen property-generation conventions.

## Integration points
Connects C++ language formatting to user-visible debugger settings, specifically stack-frame function-name display for C++ frames.

## Risks
Invalid FormatEntity syntax or property metadata breaks generated settings code or yields malformed frame display. The default embeds ANSI color tokens, so terminal/color handling must remain compatible.

## Test/build signals
Build signal is successful TableGen/property generation. Runtime validation should check the plugin.cplusplus.display.function-name-format setting and stack frame rendering for scoped, templated, qualified, and return-type-bearing C++ functions.
