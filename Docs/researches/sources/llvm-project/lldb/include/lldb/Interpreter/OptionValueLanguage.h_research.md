# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionValueLanguage.h

## Purpose
Declares a language-enum option value for LLDB language selection settings and options.

## Important APIs/Data Structures
`OptionValueLanguage` stores current/default `lldb::LanguageType`, implements `eTypeLanguage`, dump, JSON, parsing, clear, default comparison, and current/default setters/getters.

## Control Flow
Parsing resolves a language name to `LanguageType`; clear returns to the default. Consumers retrieve the language enum to select expression parsers, type systems, or source-language behavior.

## Dependencies
Depends on `OptionValue.h` and `lldb-enumerations.h`.

## Integration Points
Integrated by target and expression settings where language affects parsing, type lookup, and presentation.

## Risks
Language names and aliases must stay synchronized with LLDB language registries. The distinction between unknown, default, and explicit language is important for expression evaluation and script compatibility.

## Test/Build Signals
Build coverage comes from LLDB command and settings compilation: virtual overrides must match `OptionValue` or `OptionGroup`, type tags must stay in sync with `OptionValue::Type`, and parser errors surface through `Status`/`llvm::Error`. Runtime signals are command option parsing, tab completion, settings dump/JSON output, and reset-to-default behavior.
