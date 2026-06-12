# Research: sources/llvm-project/flang/lib/Parser/parsing.cpp

## Purpose

`parsing.cpp` implements the `Parsing` driver that opens source files, configures prescanning and preprocessing, emits preprocessed or diagnostic views of cooked source, and invokes the top-level Fortran program parser. It is the orchestration layer between source management, preprocessing, prescanning, parser state, parse-tree production, and parser diagnostics.

## Important APIs and Data Structures

- Lifecycle: `Parsing::Parsing(AllCookedSources &)`, destructor, and `ClearLog()`.
- Front-end flow: `Prescan(const std::string &, Options)` and `Parse(llvm::raw_ostream &)`.
- Emission/debug APIs: `EmitPreprocessorMacros()`, `EmitPreprocessedSource()`, `DumpCookedChars()`, `DumpProvenance()`, and `DumpParsingLog()`.
- State fields used here include `options_`, `allCooked_`, `currentCooked_`, `preprocessor_`, `messages_`, `parseTree_`, `consumedWholeFile_`, `finalRestingPlace_`, and `log_`.
- External collaborators include `AllSources`, `AllCookedSources`, `SourceFile`, `Prescanner`, `Preprocessor`, `UserState`, `ParseState`, and the top-level `program` parser.

## Control Flow

`Prescan()` saves options, clears and rebuilds source search paths, opens either standard input, a module file, or a normal source file, and reports file-open errors through parser messages. It defines standard and user-requested macros when predefinitions are present, creates a new cooked source, configures a `Prescanner` for fixed/free form, preprocessing-only mode, include expansion, and compiler directive sentinels, then prescans the top-level source provenance range.

Directive sentinels are added according to enabled language features. OpenACC, OpenMP, CUDA, and user-provided sentinels are supported; preprocessing-only mode with none of those features enabled enables the known sentinels for output fidelity. After prescan, the cooked source is marshaled into `AllCookedSources`, optional provenance-to-char mappings are compiled, and color output is enabled if requested.

`EmitPreprocessedSource()` walks cooked characters, maps them back to source positions, optionally emits `#line` directives, preserves original case where possible, handles fixed-form column placement, wraps long lines, and keeps OpenMP/OpenACC directive sentinel continuation syntax valid. `Parse()` creates `UserState` and `ParseState`, applies fixed-form/debug/log/module settings, runs `program.Parse()`, annexes parse-state messages, and records whether the whole file was consumed.

## Dependencies

This file depends on `flang/Parser/parsing.h`, `prescan.h`, `type-parsers.h`, parser messages, preprocessing, provenance, source management, and LLVM raw streams. It relies on the prescanner and cooked-source APIs for source normalization and provenance, and on parser combinators for the top-level `program` parser.

## Integration Points

`Parsing` is the front-end entry point for clients that need a parse tree, preprocessed source, macro dumps, cooked-character dumps, provenance dumps, or parser logs. It connects command-line options to prescanner behavior, OpenMP/OpenACC/CUDA directive recognition, preprocessor macro state, source search paths, and parse-state diagnostic behavior.

## Risks

Search-path ordering differs between module files and normal source files to avoid accidentally opening an alternate primary source; changing this can affect include/module resolution. Preprocessed-source emission is column-sensitive for fixed form and directive continuation, so small formatting changes can change downstream compilation. Empty non-module files get an inserted newline for diagnostic provenance. Module-file parsing defers messages, so altering `set_deferMessages()` behavior can change diagnostics.

## Test and Build Signals

Build signals include successful integration with `Prescanner`, `Preprocessor`, `AllSources`, and the top-level parser. Behavioral signals include correct opening of stdin/module/source files, search-directory ordering, macro predefinitions and undefinitions, directive sentinel recognition for OpenMP/OpenACC/CUDA, faithful preprocessed output with line directives and fixed-form wrapping, successful full-file parse detection, and useful dumps for cooked characters, provenance, and parser logs.
