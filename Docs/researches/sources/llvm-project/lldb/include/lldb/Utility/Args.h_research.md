# Research: sources/llvm-project/lldb/include/lldb/Utility/Args.h

## Purpose

`Args.h` declares command-line argument parsing and storage utilities, plus `OptionsWithRaw` for commands that combine parsed options with an uninterpreted raw suffix.

## Important APIs and Data Structures

- `Args::ArgEntry` owns a null-terminated argument string, quote character, and optional original column.
- `Args` stores entries and a trailing-null argv vector.
- APIs include `SetCommandString()`, command-string reconstruction, argument access, append/insert/replace/delete, `Shift()`, `Unshift()`, `SetArguments()`, `GetArgumentVector()`, and `GetConstArgumentVector()`.
- Static helpers convert encodings/register names, shell-escape arguments, encode/expand escape sequences, and escape LLDB command arguments.
- `OptionsWithRaw` exposes parsed option args, the delimiter-bearing option string, and the raw suffix.

## Control Flow

`Args` copies a command string, tokenizes it according to whitespace, quotes, and backslash escaping, and keeps C-string pointers synchronized with owned entries. Mutating methods update entries and argv state. `OptionsWithRaw` detects an option prefix and unquoted `--` delimiter; otherwise the input is treated as raw text.

## Dependencies

The header depends on `Environment`, `FileSpec`, `StringList`, LLDB encoding/register enums, LLVM string utilities, array refs, optional values, and standard vectors/strings.

## Integration Points

Command interpreters, option parsers, launch configuration, environment conversion, register commands, and shell execution paths use this utility.

## Risks

Quoting and escaping rules must preserve user intent and original cursor positions for completion. Returned argv pointers are invalidated by mutation. `OptionsWithRaw` relies on delimiter parsing and is only intended for dash-leading option forms.

## Test/Build Signals

Signals include round-trip parsing/reconstruction for quoted commands, argv null termination, escape sequence encode/expand behavior, shell-safe argument generation, and correct raw suffix parsing around `--`.
