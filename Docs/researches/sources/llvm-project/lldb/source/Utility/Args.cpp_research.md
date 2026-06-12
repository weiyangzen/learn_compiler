# Research: sources/llvm-project/lldb/source/Utility/Args.cpp

## Purpose
`Args.cpp` implements command-line argument storage, shell-like splitting, quoting reconstruction, argv-vector access, escape sequence conversion, shell-safe escaping, and `OptionsWithRaw` splitting for LLDB commands that have option prefixes plus raw suffix text.

## Important APIs/data structures
The main type is `Args`, backed by `m_entries` and `m_argv`. Each `ArgEntry` owns a null-terminated character buffer plus quote and optional column metadata. Key APIs include constructors from strings, `SetCommandString`, `GetCommandString`, `GetQuotedCommandString`, `GetArgumentVector`, `AppendArgument(s)`, `InsertArgumentAtIndex`, `ReplaceArgumentAtIndex`, `DeleteArgumentAtIndex`, `GetShellSafeArgument`, `StringToEncoding`, `StringToGenericRegister`, `EncodeEscapeSequences`, `ExpandEscapedCharacters`, and `EscapeLLDBCommandArgument`. `OptionsWithRaw` stores parsed options, raw suffix, and delimiter-aware argument strings.

## Control flow
`SetCommandString` trims spaces/tabs, repeatedly calls `ParseSingleArgument`, records column offsets, and rebuilds `m_argv` with a trailing null. `ParseSingleArgument` handles whitespace, backslash escaping, and single, double, or backtick quote scopes; double quotes use `ParseDoubleQuotes` for limited escapes. Mutating APIs preserve the invariant that `m_argv.size() == m_entries.size() + 1`. `OptionsWithRaw` scans arguments until an unquoted `--` delimiter; if found, it parses the prefix as `Args` and leaves the rest as raw text.

## Dependencies
The file depends on `Args.h`, `FileSpec.h`, `Stream.h`, `StringList.h`, and LLVM `StringSwitch`. It uses C string helpers for escape parsing and LLDB encoding/register constants.

## Integration points
Command interpreters, option parsers, launch/debugger process setup, register-name parsing, and shell command generation all use this utility. The raw suffix behavior is important for commands that forward expressions, scripts, or user text after `--`.

## Risks
The parser is only shell-like, not a full shell parser, so behavior around unmatched quotes, backslashes, and shell-specific metacharacters can surprise callers. `GetArgumentVector` intentionally returns `nullptr` for empty argument lists despite a comment noting `execve`/`posix_spawnp` undefined behavior. Pointer stability depends on updating `m_argv` whenever `m_entries` is changed.

## Test/build signals
`Args.cpp` is built into `lldbUtility`. Strong tests cover quote splitting, escaped characters, raw suffix detection, column metadata, argv null termination, and shell-specific escaping for bash/fish/tcsh/zsh/sh.
