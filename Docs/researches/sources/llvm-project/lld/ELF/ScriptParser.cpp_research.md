# Research: sources/llvm-project/lld/ELF/ScriptParser.cpp

## Purpose

This file implements the recursive-descent parser for ELF linker scripts and related script-like inputs. It parses full linker scripts, version scripts, dynamic lists, `--defsym`, memory and PHDR blocks, output-section descriptions, input-section patterns, section classes, overlays, symbol assignments, byte commands, expressions, and built-in linker-script functions. Parsed data is written directly into `Ctx`, `ctx.arg`, and `ctx.script`.

## Important APIs/Data Structures

The private `ScriptParser` class derives from `ScriptLexer`. Its top-level methods are `readLinkerScript`, `readVersionScript`, `readDynamicList`, and `readDefsym`. It owns a `Ctx &` and tracks `activeProvideSym` to distinguish references collected under `PROVIDE`.

Important parser products include `SymbolAssignment`, `ByteCommand`, `OutputDesc`, `OutputSection`, `InputSectionDescription`, `SectionClassDesc`, `PhdrsCommand`, `NoCrossRefCommand`, `MemoryRegion`, `SymbolVersion`, and expression closures (`Expr`) that evaluate later against linker layout state.

Key parsing clusters include directive readers, file/input readers, section readers, sort and pattern readers, output-section attribute readers, expression parsing, version-symbol parsing, and memory-region parsing.

## Control Flow

The top-level script parser loops through tokens with `readStmts` and dispatches in `readLinkerScriptStmt`. Directives such as `ENTRY`, `INPUT`, `GROUP`, `OUTPUT_FORMAT`, `PHDRS`, `MEMORY`, `SECTIONS`, `VERSION`, `NOCROSSREFS`, and `INCLUDE` mutate context or append script commands.

`SECTIONS` parses nested output-section descriptions. Each output section may have address/type directives, LMA and alignment expressions, constraints, input-section descriptions, assignments, byte commands, fillers, memory regions, load regions, and PHDR references. `OVERLAY` creates multiple output sections with shared VMA and consecutive LMA, plus an assignment to advance dot by the largest overlay section. `CLASS` stores reusable input-section groups.

Expression parsing uses operator precedence: `readExpr` sets expression lexing mode, `readExpr1` combines binary operators by precedence, `readPrimary` handles unary operators, literals, symbols, dot, and built-in functions. Expressions are closures evaluated later, which lets them reference final section sizes, addresses, memory regions, and symbol values.

Version and dynamic-list parsing switch to `VersionNode` lexing, read `global:`/`local:` scopes and `extern "C"`/`extern "C++"` blocks, and populate version pattern vectors.

## Dependencies

The file depends on parser/lexer headers, configuration, driver file lookup, input files, linker script structures, output sections, symbol table/symbols, target information, LLVM strings, ELF constants, filesystem/path utilities, math helpers, and time profiling. Within the listed subset it consumes `OutputSections.h`, `ScriptLexer.h`, and implements `ScriptParser.h`; its section/no-cross-reference outputs are later consumed by `OutputSections.cpp` and `Relocations.cpp`.

## Integration Points

`addFile` integrates script `INPUT`/`GROUP` handling with the driver, search paths, sysroot handling, `-l` library lookup, and script-relative paths. Output-section parsing integrates directly with `OutputSection` fields. Version parsing integrates with `ctx.arg.versionDefinitions` and `dynamicList`. `NOCROSSREFS` commands integrate with relocation scanning. Built-in functions such as `ADDR`, `LOADADDR`, `SIZEOF`, `ALIGNOF`, `ORIGIN`, and `LENGTH` connect script expressions to layout state.

## Risks

The grammar is intentionally permissive and compatibility-driven, so ambiguity is common, especially around section addresses versus directives, fillers, quoted names, and filename-pattern syntax. Expression closures defer errors and values until layout time, so parse success does not mean evaluation success. Direct mutation of `ctx.arg` and `ctx.script` can leave partial state after errors. INCLUDE recursion relies on lexer buffer swapping and active filename tracking. Some GNU linker semantics are simplified, such as `DATA_SEGMENT_RELRO_END` and `FILL`.

## Test/Build Signals

Behavioral tests should cover each top-level parser, INCLUDE nesting, file lookup modes, OUTPUT_FORMAT target selection, MEMORY/REGION_ALIAS, PHDRS, OVERLAY, CLASS, `INSERT AFTER/BEFORE`, input-section sorting and `EXCLUDE_FILE`, `KEEP`, `INPUT_SECTION_FLAGS`, output-section type/directive parsing, fillers and byte commands, symbol assignment operators, `PROVIDE`/`HIDDEN`, built-in functions, ternary and precedence behavior, version scripts, dynamic lists, and no-cross-reference commands. Build signal is successful compilation of parser closures and compatibility with the structures consumed by output-section and relocation phases.
