# Research: sources/llvm-project/lldb/source/Interpreter/OptionGroupFormat.cpp

## Purpose
This file implements a reusable format option group for LLDB commands that display data. It supports LLDB format names, GDB-style format suffixes, byte sizes, and counts.

## Important APIs/Data Structures
Core APIs are the constructor, `GetDefinitions`, `SetOptionValue`, `ParserGDBFormatLetter`, and `OptionParsingStarting`. State includes `m_format`, `m_byte_size`, `m_count`, previous GDB format/size letters, and `m_has_gdb_format`.

## Control Flow
The constructor copies default option definitions and optionally overrides usage text. `GetDefinitions` omits size/count options when their defaults disable them. `SetOptionValue` parses `--format`, `--size`, `--count`, or `--gdb-format`; GDB parsing consumes an optional count then format/size letters, fills missing pieces from previous defaults, and validates whether byte size/count are enabled.

## Dependencies
The file depends on `OptionParser`, `CommandInterpreter`, `ExecutionContext`, `Target`, LLDB format enums, option value parsing, and target architecture address-byte size for `a` GDB format.

## Integration Points
Memory read, register, disassembly, and value display commands can share this group. `CommandInterpreter::ResolveCommandImpl` can translate command suffixes like `/x` into `--gdb-format` when a command supports that long option.

## Risks
GDB format parsing preserves previous format and size letters across parses, so reset behavior is important. Disabled count or size defaults must be chosen carefully; otherwise commands may accept unsupported display shapes or reject useful ones. Address-info format needs target architecture context for byte size.

## Test/Build Signals
Tests should cover `--format`, `--size`, `--count`, combined GDB strings, disabled size/count modes, suffix translation, target address size, and parse reset. Build signals include compile errors when format enum names or `OptionDefinition` layout changes.
