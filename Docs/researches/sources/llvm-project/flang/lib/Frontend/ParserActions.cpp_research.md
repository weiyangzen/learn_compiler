# Research: sources/llvm-project/flang/lib/Frontend/ParserActions.cpp

## Purpose
This file provides small parser-oriented action helpers used by concrete frontend actions. It exposes access to cooked sources, lowers a completed parse tree through a lowering bridge, formats preprocessed output, and implements debug dumps/unparsing for parse trees, provenance, Pre-FIR trees, symbol-aware unparsing, module-aware unparsing, parsing logs, and parse-tree size measurement.

## Important APIs/Data Structures
Key functions include `getAllCooked()`, `parseAndLowerTree()`, `dumpTree()`, `dumpProvenance()`, `dumpPreFIRTree()`, `formatOrDumpPrescanner()`, `debugMeasureParseTree()`, `debugUnparseNoSema()`, `debugUnparseWithSymbols()`, `debugUnparseWithModules()`, and `debugDumpParsingLog()`. `MeasurementVisitor` is a parser tree walker visitor that counts objects and total static object size. The functions operate on `CompilerInstance`, parser `Parsing`, parser `Program`, semantic contexts, and `lower::LoweringBridge`.

## Control Flow
Most helpers assume prior prescan/parse or semantic setup by `FrontendAction`. `parseAndLowerTree()` retrieves the parse tree and calls `LoweringBridge::lower()`. Dump helpers read parser state and write to `llvm::outs()`. `formatOrDumpPrescanner()` chooses macro listing, cooked character dump, or preprocessed source emission based on preprocessor options, then emits prescanner diagnostics. `debugMeasureParseTree()` runs parsing itself, reports parse failures, emits messages, walks the parse tree, and prints aggregate counts. Unparse helpers select parser or semantic unparsing paths and pass language options and encoding.

## Dependencies
The file depends on Flang parser dumping, provenance, source, parsing, and unparsing APIs; semantic unparse helpers; lowering bridge and Pre-FIR tree builder; `CompilerInstance`; and LLVM raw streams.

## Integration Points
`FrontendActions.cpp` calls these helpers from debug, preprocessing, and codegen actions. The lowering bridge used by codegen consumes the parse tree through `parseAndLowerTree()`. Preprocessing output is routed through compiler instance output streams after `formatOrDumpPrescanner()` fills a string buffer.

## Risks
Many functions assume `parseTree()` is present and will assert or dereference if called before successful parsing. `debugMeasureParseTree()` invokes parsing independently and has its own failure logic, so it differs from the common `runParse()` path. `debugUnparseNoSema()` hardcodes UTF-8 and capitalization/backslash options with a TODO to source options from `CompilerInvocation`, which can drift from user-selected encoding or escape behavior. `dumpPreFIRTree()` uses default lowering options, so its debug output may not match full codegen lowering options.

## Test/Build Signals
Tests should cover `-E`, `-dM`, no-reformat preprocessing, parse-tree dumps with and without semantics, provenance dumps, parse-tree measurement failure and success, unparse variants, parsing log instrumentation, and Pre-FIR dump diagnostics. Build signals include parser visitor/unparse API changes and lowering bridge signature changes.
