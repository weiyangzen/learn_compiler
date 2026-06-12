# Research: sources/llvm-project/lldb/source/Commands/CommandObjectLanguage.cpp

## Purpose
This file implements the `language` multiword command, a container for source-language-specific LLDB commands.

## Important APIs/Data Structures
`CommandObjectLanguage` derives from `CommandObjectMultiword`. The key external API is `LanguageRuntime::InitializeCommands(this)`, which populates the command object with language-specific subcommands.

## Control Flow
The constructor creates the `language` command with syntax `language <language-name> <subcommand> [<subcommand-options>]`, delegates subcommand population to `LanguageRuntime`, and installs long help explaining that language-specific commands may also be usable directly when stopped in a frame of that language. The destructor is defaulted.

## Dependencies
The file depends on `CommandObjectLanguage.h` and `lldb/Target/LanguageRuntime.h`. Actual language subcommands are supplied elsewhere by language runtime implementations rather than hard-coded in this file.

## Integration Points
This command is a registry hook for language runtimes. It also documents a command interpreter integration where language-specific commands can be found without the `language <name>` prefix when the stopped frame's language makes the command unambiguous.

## Risks
Because subcommands are populated externally, missing or failed language runtime initialization would leave the command sparse. Direct invocation of language commands depends on ambiguity handling in the interpreter, so adding similarly named Python or user commands can change resolution.

## Test/Build Signals
Build confirms the language runtime API is available. Runtime tests should check that language runtimes populate expected subcommands and that `help language` includes the long help about direct language-specific command invocation.
