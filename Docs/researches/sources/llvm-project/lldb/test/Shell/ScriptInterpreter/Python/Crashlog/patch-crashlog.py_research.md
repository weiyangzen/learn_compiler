# Research: sources/llvm-project/lldb/test/Shell/ScriptInterpreter/Python/Crashlog/patch-crashlog.py

## Purpose
This helper patches crashlog templates with the generated executable path, executable name, UUID, and symbol-relative addresses. It keeps crashlog tests independent from build-directory paths and object layout variation.

## Important APIs/Data Structures
`CrashLogPatcher` stores crashlog text, binary path, symbol offsets, and a JSON-mode flag. It uses `SYMBOL_REGEX` for `nm` text symbols and `UUID_REGEX` for `dwarfdump --uuid` output. Public methods are `patch_executable`, `patch_uuid`, `patch_addresses`, and `remove_metadata`.

## Control Flow
The script parses CLI arguments, loads a JSON offsets map, reads the crashlog, applies executable and UUID substitutions, replaces `@symbol@` tokens with symbol address plus requested offset, optionally strips leading metadata, and writes the crashlog back in place.

## Dependencies
It depends on Python standard modules, external `dwarfdump` and `nm`, the binary's symbol table, and crashlog templates containing `@EXEC@`, `@NAME@`, `@UUID@`, or symbol tokens.

## Integration Points
Crashlog lit tests can run this script after building a test binary and before invoking LLDB's crashlog parser. JSON mode adjusts addresses by the Mach-O image base and emits integer-style values for `.ips` templates.

## Risks
The regexes assume specific `nm` and `dwarfdump` output forms. In-place writes can corrupt a fixture if invoked on a source template rather than a temporary copy. Symbol names must match the offset map without leading underscore.

## Test and Build Signals
Signals include patched crashlogs with no unresolved `@...@` placeholders, successful `dwarfdump --uuid` and `nm` invocations, and LLDB crashlog tests resolving frames at the expected symbols.
