# Research: sources/llvm-project/clang-tools-extra/modularize/Modularize.cpp

## Purpose
This file implements the `modularize` command-line tool. It checks headers for module-safety problems, can run module-map coverage checks, and can delegate to module-map generation assistant mode.

## Important APIs/data structures
Command-line options are declared with `llvm::cl` for input lists/module maps, frontend arguments, prefixes, assistant output, problem-file lists, root modules, block-check behavior, coverage controls, and file-list display. Core local structures include `Location`, `Entry`, `HeaderEntry`, `HeaderContents`, and `EntityMap`. Frontend integration uses `CollectEntitiesVisitor`, `CollectEntitiesConsumer`, `CollectEntitiesAction`, `ModularizeFrontendActionFactory`, plus a lightweight compile-check action factory.

## Control flow
`main()` records `Argv0` and `CommandLine`, parses options, loads headers/module maps through `ModularizeUtilities`, optionally generates a module map via `createModuleMap()`, runs coverage checks for module-map inputs unless disabled, and then compiles headers with `ClangTool`. The modularize arguments adjuster injects dependency headers with `-include`, suppresses warnings with `-w`, and defaults header compilation to C++ unless `-x` is supplied. AST consumers collect file-context definitions and macro definitions into `EntityMap`, while `PreprocessorTracker` checks macro/conditional consistency and includes inside namespace/extern blocks. After tool execution, `main()` reports duplicate definitions, inconsistent macros/conditionals, and headers whose contents differ depending on inclusion path.

## Dependencies
The file depends on `Modularize.h`, `ModularizeUtilities.h`, `PreprocessorTracker.h`, Clang AST/frontend/tooling/preprocessor/driver option APIs, LLVM command-line, filesystem, memory buffer, path, and option utilities.

## Integration points
It is the top-level orchestrator for `ModularizeUtilities`, `CoverageChecker`, `ModuleAssistant`, and `PreprocessorTracker`. It also exposes the global `Argv0` and `CommandLine` variables declared in `Modularize.h`, used for diagnostics and generated module-map comments.

## Risks
The checker intentionally skips many AST traversal categories to focus on declarations/macros; changes in traversal policy can affect false positives or false negatives. `findInputFile()` assumes an input exists in parsed frontend args. Header-content mismatch logic depends on stable `FileEntryRef` identity and sorted `HeaderEntry` comparisons. Assistant mode exits before checks, so option combinations must be interpreted carefully.

## Test/build signals
Build success requires Clang Tooling, driver option tables, and preprocessor tracker integration. Runtime signals include nonzero exit for duplicate entities, inconsistent macros/conditionals, compile failures, coverage warnings/errors, or content mismatches; assistant mode returns success if module-map generation succeeds.
