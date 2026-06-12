# Research: sources/llvm-project/lldb/source/Interpreter/ScriptInterpreter.cpp

## Purpose
Provides the base scripting interpreter implementation and common bridging helpers between SB API wrapper objects and LLDB private objects. It also implements scripting IO redirection used when running interpreter commands with or without user IO.

## Important APIs and Data Structures
- `ScriptInterpreter` stores `Debugger &` and `ScriptLanguage` and provides default unsupported behavior for callbacks/module imports.
- `GetOpaqueTypeFromSB*` helpers unwrap SB API classes into private shared pointers or values.
- `SanitizedScriptingModuleName` normalizes module names for scripting imports.
- `ScriptInterpreterIORedirect` manages input/output/error file handles and an optional communication read thread.

## Control Flow
Base callback/module methods report unsupported errors. Language conversion switches between none, Python, Lua, and unknown. Opaque helpers return locked weak pointers, cloned statuses, or copied private objects. IO redirection either opens `/dev/null`-style files when IO is disabled or creates a pipe whose read thread forwards script output to a `CommandReturnObject` stream; destruction closes the write end, joins the read thread, and disconnects.

## Dependencies
Includes debugger, host file/pipe/pseudoterminal/connection support, command return objects, SB wrapper internals, value object locking, status/stream utilities, and Windows-specific connection support where needed.

## Integration Points
Derived Python/Lua interpreters inherit this base. Breakpoint/watchpoint command setup, `command script import`, SB API callback bridging, and command-result IO handling all pass through these helpers.

## Risks
Many methods depend on access to SB private members, so SB layout changes can break this bridge. IO redirection has platform-specific file descriptor ownership and read-thread lifecycle concerns. Sanitization is Python-biased and documented as needing rework for other languages.

## Test/Build Signals
Tests should cover SB-to-private unwrapping, unsupported base errors, sanitized module names including reserved words, no-IO redirection, command-result pipe redirection, and script output flushing/destruction behavior on POSIX and Windows where applicable.
