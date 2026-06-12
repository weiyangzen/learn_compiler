# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/CallHierarchyTests.cpp

## Purpose
`CallHierarchyTests.cpp` validates clangd's call hierarchy implementation for incoming and outgoing relationships across C++, Objective-C, declarations, definitions, call sites, fields, variables, enum constants, and multi-file workspaces.

## Important APIs/Data Structures
The tests exercise `prepareCallHierarchy()`, `incomingCalls()`, and `outgoingCalls()` from xref/call hierarchy support. Data structures under test include `CallHierarchyItem`, `CallHierarchyIncomingCall`, and `CallHierarchyOutgoingCall`. Helpers provide stream printers and gMock matchers for item names, details, files, selection ranges, caller/callee fields, and call-site ranges.

## Control Flow
Each test constructs annotated source with `Annotations`, builds an AST with `TestTU` or a multi-file `TestWorkspace`, creates an index, prepares hierarchy items at a position, and checks recursive incoming or outgoing call levels. Multi-file tests open files from the workspace and verify consistent behavior from call sites, declarations, and definitions. Objective-C tests use `.mi` headers and `.m` implementations to keep parsing mode and USRs coherent.

## Dependencies
The file depends on clangd `Annotations`, `ParsedAST`, `TestFS`, `TestTU`, `TestWorkspace`, and `XRefs`, plus LLVM path helpers, gMock, and gTest. It relies on clangd index construction and reference collection to connect cross-file callers and callees.

## Integration Points
The tested APIs back LSP call hierarchy requests, including `textDocument/prepareCallHierarchy`, incoming calls, and outgoing calls. The file complements LSP-level tests by exercising the semantic core directly over AST and index objects.

## Risks
USR and language-mode differences are important: C headers, C++ headers, and Objective-C methods can produce different identities. Macro-expanded declarations can put caller declarations and call ranges in different files, which the protocol cannot fully represent. Qualified-name details, range grouping, and cross-file index contents must stay consistent with symbol collector behavior.

## Test/Build Signals
The file is part of `ClangdTests`. Passing signals are `CallHierarchy.*` tests producing expected hierarchy items, caller/callee names, details, and source ranges across one-file and multi-file C++/Objective-C scenarios.
