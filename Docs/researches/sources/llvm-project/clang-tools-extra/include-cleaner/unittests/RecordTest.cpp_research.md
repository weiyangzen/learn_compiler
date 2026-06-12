# Research: sources/llvm-project/clang-tools-extra/include-cleaner/unittests/RecordTest.cpp

## Purpose
This file tests include-cleaner's recording layer: AST roots, preprocessing include/macro references, and IWYU pragma metadata. It ensures downstream analysis receives stable, filtered records.

## Important APIs/data structures
`RecordASTTest` records `RecordedAST::Roots` through an `ASTFrontendAction`. `RecordPPTest` records `RecordedPP::Includes` and `RecordedPP::MacroReferences` through `PPCallbacks`. `PragmaIncludeTest` records `PragmaIncludes` and checks `shouldKeep()`, `isPrivate()`, `getPublic()`, `getExporters()`, and `isSelfContained()`. Custom matchers validate named declarations, files, and include spellings.

## Control flow
AST tests build translation units and assert that only top-level main-file declarations, including macro-expanded declarations, become roots while included declarations and implicit template instantiations do not. Preprocessor tests run preprocess-only actions to capture include directives, resolved/missing headers, macro references in main-file spelling/expansion locations, and conditional macro references. Pragma tests run preprocessing over in-memory headers and inspect recorded keep, export, associated, private, always-keep, and self-contained state.

## Dependencies
The file uses include-cleaner `Record` and `Types`, Clang frontend actions, compiler invocation utilities, diagnostics, source/file managers, VFS, PCH container operations, `TestAST`, command-line test helpers, standard-library mappings, LLVM annotations, and gtest/gmock.

## Integration points
Recorded AST roots feed `walkUsed()` and `analyze()`. Recorded includes and macro references are the preprocessor side of include-cleaner analysis. `PragmaIncludes` integrates IWYU comments with file-manager independent storage so records can outlive one `FileManager`/`SourceManager` and be queried with another.

## Risks
Macro reference capture is highly location-sensitive and distinguishes main-file refs, macro-expansion refs, shadowed macro parameters, undef sites, and redefinitions. Pragma state must survive repeated recordings and unnamed memory buffers. Associated-header heuristics can be sensitive to include order and file naming.

## Test/build signals
Passing tests show that includes, unresolved includes, macro references, conditional refs, IWYU keep/export/private/associated pragmas, self-contained detection, stdlib exports, unnamed-buffer exports, and lifetime behavior are recorded as expected.
