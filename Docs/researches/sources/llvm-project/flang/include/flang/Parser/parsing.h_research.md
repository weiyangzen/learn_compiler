# Research: sources/llvm-project/flang/include/flang/Parser/parsing.h

## Purpose

This header declares `Fortran::parser::Parsing`, the high-level driver object that owns the state for prescanning, preprocessing, parsing, diagnostics, debug dumps, and access to the resulting parse tree for one parsing operation.

## Important APIs/data structures

- `Parsing(AllCookedSources &)` ties the driver to the shared cooked-source collection.
- `Prescan(const std::string &path, Options)` reads and cooks source before parsing.
- `Parse(llvm::raw_ostream &debugOutput)` runs the parser and stores `std::optional<Program> parseTree_`.
- Accessors expose `AllCookedSources`, current `CookedSource`, `Messages`, parse tree, `consumedWholeFile_`, and `finalRestingPlace_`.
- Output helpers include `EmitPreprocessedSource`, `EmitPreprocessorMacros`, `DumpCookedChars`, `DumpProvenance`, `DumpParsingLog`, and `ClearLog`.
- `EmitMessage` maps a cooked `CharBlock` back through provenance and delegates diagnostic emission to `AllSources`.

## Control flow

The typical flow is construction with `AllCookedSources`, `Prescan` of a path with options, optional dump or macro emission, then `Parse`. `Prescan` uses the internal `Preprocessor` and establishes `currentCooked_`. `Parse` records whether the whole file was consumed, where parsing stopped, and the top-level `Program` tree when successful enough to produce one.

## Dependencies

The class depends on `instrumented-parser.h`, `message.h`, `options.h`, `parse-tree.h`, `provenance.h`, and `preprocessor.h`. It also depends on LLVM `raw_ostream` for diagnostics and dumps.

## Integration points

- Frontend drivers call `Prescan` and `Parse` to obtain parser messages and `Program`.
- Diagnostic paths use `AllCookedSources` and `AllSources` provenance services.
- Preprocessor state is embedded so macro definitions and preprocessed output are available through the same driver.
- Instrumented parsing support integrates through `ParsingLog`.

## Risks

- `currentCooked_` is a raw pointer and must be set by prescanning before `cooked()` is used.
- `parseTree_` being optional means consumers must handle failed or incomplete parses.
- The driver stores options and preprocessing state, so object reuse must respect `ClearLog` and current-source assumptions.
- Message source locations rely on accurate cooked-to-original provenance mapping.

## Test/build signals

Build signals include successful compilation of parser driver users. Runtime tests should exercise preprocessing, parsing, failed parses, message emission with source echo, preprocessed-source output, provenance dumps, and parsing-log clearing.
