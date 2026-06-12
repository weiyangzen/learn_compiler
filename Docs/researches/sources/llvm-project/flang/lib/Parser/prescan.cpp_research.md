# Research: sources/llvm-project/flang/lib/Parser/prescan.cpp

## Purpose

`prescan.cpp` implements Flang's character-level Fortran prescanner. It converts raw source provenance ranges into cooked token text, handling fixed/free source form, continuation, comments, labels, Hollerith and character literals, compiler directives, `INCLUDE`, preprocessor directives, macro replacement, and source-form changes before the grammar parser sees the stream.

## Important APIs and Data Structures

- `Prescanner::Prescan(ProvenanceRange)` initializes raw source bounds and scans statements until the range is exhausted.
- `Prescanner::Statement()` is the central dispatcher for comments, include lines, preprocessor directives, compiler directives, and ordinary source.
- `LineClassification` categorizes each line as comment, preprocessor directive kind, include, compiler directive, macro-expanded directive, or source.
- Token emission uses `TokenSequence`, provenance helpers, `CookedSource`, and `AllSources::CompilerInsertionProvenance()` for inserted spaces and escapes.
- Continuation helpers include `FixedFormContinuationLine()`, `FreeFormContinuationLine()`, `Continuation()`, `SourceLineContinuation()`, and `CompilerDirectiveContinuation()`.
- Literal/token helpers include `NextToken()`, `QuotedCharacterLiteral()`, `Hollerith()`, `HandleExponent()`, and `HandleKindSuffix()`.

## Control Flow

`Prescan()` sets the active source pointer range, checks nesting depth, and repeatedly calls `Statement()`. `Statement()` classifies the current line, initializes statement state, tokenizes with repeated `NextToken()` calls, applies macro replacement, may reclassify the macro-expanded token sequence, handles post-macro continuation, lowercases tokens where appropriate, clips comments, and finally calls `CheckAndEmitLine()`.

Line classification first checks source-form-specific compiler directive and comment rules, then Fortran `INCLUDE`, then C-preprocessor directives. Includes open a nested source file and recursively run a child `Prescanner`. Preprocessor directives are tokenized with `inPreprocessorDirective_` set and delegated to `Preprocessor::Directive()`. Compiler directives normalize sentinels, preserve directive identity, and handle OpenMP/OpenACC/CUDA conditional compilation specially.

## Dependencies

This implementation depends on `prescan.h`, character classification/encoding helpers, `Messages`, `Preprocessor`, `SourceFile`/`AllSources`, `TokenSequence`, `CookedSource`, LLVM raw streams, and language feature controls. It also relies on provenance mappings remaining accurate across raw source, macro expansion, included files, and compiler-inserted characters.

## Integration Points

The prescanner feeds cooked source into later parser stages and is also called by the preprocessor for directive tokenization. It owns Fortran `INCLUDE` expansion, interacts with `Preprocessor::MacroReplacement()`, adds included-file provenance with `AllSources::AddIncludedFile()`, and emits diagnostics through `Messages`. Compiler directive sentinel registration lets OpenMP, OpenACC, CUDA, and vendor directives pass through as parser-visible lines.

## Risks

The highest-risk areas are continuation handling across source forms, macro-expanded directive reclassification, preservation of provenance after token mutation, fixed-form label and right-margin behavior, and character literal padding/truncation. Small whitespace changes can alter whether tokens combine, whether a line is a directive or source, or whether macro replacement sees one token or multiple tokens. Include recursion is bounded, but circular includes still rely on diagnostics rather than recovery.

## Test and Build Signals

Useful signals include successful Flang parser builds, preprocessing-only output tests, fixed/free form continuation tests, include and nested include tests, compiler directive continuation tests, macro replacement around directives and character literals, Hollerith and escaped character literal tests, and diagnostics preserving correct file/line locations through includes and macros.
