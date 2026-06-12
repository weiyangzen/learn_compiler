# Research: sources/gperf/src/input.cc

## Purpose
`input.cc` implements gperf’s input-file reader and parser. It reads the full source file into memory, normalizes line endings, splits the file into declarations/keywords/trailing-code sections, updates global options from `%` directives, parses keyword lines, and materializes a linked list of keyword objects through a factory interface.

## Important APIs/Data Structures
The implementation defines helper functions `pretty_input_file_name()`, `is_declaration()`, `is_declaration_with_arg()`, and `is_define_declaration()`.
The main template class is `Input<KT>`, declared in `input.h`; this file implements its constructor, `read_input()`, destructor, and the explicit instantiation `Input<KeywordExt>`.
Persistent parsed state includes `_input`/`_input_end`, verbatim declaration/code spans, `_struct_decl`, `_return_type`, `_struct_tag`, `_head`, and `_charset_dependent`.

## Control Flow
`read_input()` is a full pipeline:
1. Read the entire file with `fread_file`.
2. Convert CRLF to LF in place.
3. Scan for up to two `%%` separators and decide whether the first section is declarations or keywords based on `option[TYPE]` and whether the first section contains `%` lines.
4. Parse the declarations section line by line, handling `%{...%}` verbatim blocks, many `%foo` and `%define foo ARG` directives, and optional struct-type text accumulation.
5. If `--struct-type`/`%struct-type` is active, canonicalize the collected struct declaration, derive `_struct_tag`, and synthesize `_return_type`.
6. Parse keyword lines, handling comments, quoted ANSI-C-style strings with escape processing, delimiter splitting, optional per-line attribute tails when `TYPE` is enabled, and list construction through the supplied keyword factory.
7. Store the raw input buffer for later lifetime management.
The destructor frees the synthesized declaration/type strings and the raw input buffer.

## Dependencies
The file includes `config.h`, `input.h`, standard C headers, `options.h`, and `read-file.h`. It depends heavily on the global `option` object for parser configuration and on `Keyword_Factory<KT>` and `Keyword_List<KT>` for object creation and storage.

## Integration Points
`main.cc` constructs `Input<KeywordExt>` and consumes the resulting `_head` list plus the parsed declaration/code metadata.
`keyword.h` and its factory abstraction decouple this parser from the concrete keyword subtype.
Many downstream phases depend on fields produced here: `search` uses the keyword list, while `output` uses `_struct_decl`, `_return_type`, `_struct_tag`, verbatim code spans, and `_charset_dependent`.

## Risks
The parser is stateful, global-option-driven, and eager: a malformed directive or string causes immediate `exit(1)`, so there is no recovery path.
Manual string building for struct declarations and per-line `rest` data creates several ownership-sensitive allocations.
Some syntax heuristics, especially the one-separator interpretation of declarations vs. additional code, are intentionally context-sensitive and could surprise users with unusual inputs.

## Test/Build Signals
This file contains many explicit parse-time diagnostics that act as negative-path tests: unterminated `%{`, junk after directives, malformed escape sequences, invalid switch counts, and missing keywords all terminate with precise error messages.
Correct end-to-end generation from representative gperf input files is the strongest integration signal because it exercises directive parsing, string parsing, delimiter handling, and metadata extraction together.
