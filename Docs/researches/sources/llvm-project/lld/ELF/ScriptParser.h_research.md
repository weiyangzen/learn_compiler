# Research: sources/llvm-project/lld/ELF/ScriptParser.h

## Purpose

This header exposes the entry points for parsing ELF linker-script-related inputs. It declares functions for full linker scripts, version scripts, dynamic lists, and `--defsym` expressions, plus a wildcard detector used by version-symbol parsing.

## Important APIs/Data Structures

The file forward-declares `Ctx` and includes LLVM memory-buffer support. The public API is intentionally small:

- `readLinkerScript(Ctx &, MemoryBufferRef)` parses a full linker script and updates linker configuration/script state.
- `readVersionScript(Ctx &, MemoryBufferRef)` parses symbol version definitions.
- `readDynamicList(Ctx &, MemoryBufferRef)` parses dynamic-list symbol patterns.
- `readDefsym(Ctx &, MemoryBufferRef)` parses one `symbol=value` assignment expression.
- `hasWildcard(StringRef)` reports whether a pattern contains wildcard metacharacters.

No parser class is exposed here; `ScriptParser.cpp` keeps the recursive-descent parser private.

## Control Flow

Callers provide a memory buffer and context, and the implementation constructs a private parser for that buffer. Each function selects a different top-level grammar. The parser mutates `Ctx` members such as script commands, argument-derived settings, version definitions, dynamic-list patterns, undefined symbols, search paths, output format settings, and memory/PHDR command lists.

## Dependencies

The header depends only on lld common LLVM aliases and `llvm::MemoryBufferRef`. Within the listed subset, `ScriptParser.cpp` implements the declarations and `ScriptLexer.h` supplies the lexer base used internally.

## Integration Points

These functions are integration boundaries between driver option handling and linker-script semantics. Options such as `--script`, `--version-script`, `--dynamic-list`, and `--defsym` can call into these APIs after reading file contents or constructing memory buffers. Parsed output then influences `OutputSections` and `Relocations` through `LinkerScript` command lists, no-cross-reference commands, memory regions, PHDRs, section descriptions, and symbol assignments.

## Risks

Because this header hides parser internals, changes to script grammar must preserve these entry-point contracts. The functions mutate shared `Ctx` state rather than returning parse trees, so partial parse errors can leave partially appended commands. `hasWildcard` is simple and only checks for `?`, `*`, and `[`, so it must remain aligned with the version-pattern matching expectations in the implementation.

## Test/Build Signals

Build signal is API consistency with callers and `ScriptParser.cpp`. Behavioral tests should cover each top-level entry point independently: full linker scripts, anonymous and named version scripts, dynamic-list rejection of `local:` scope, `--defsym` expression parsing, wildcard detection, and diagnostics for trailing tokens after version/dynamic/defsym inputs.
