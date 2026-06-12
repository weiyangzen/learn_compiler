# Research: sources/llvm-project/clang-tools-extra/test/modularize/Inputs/IncludeInNamespace.h

## Purpose
This file is a modularize test fixture: include-inside-namespace fixture. It supplies controlled declarations, include relationships, macro guards, or intentionally problematic structure for modularize tests that analyze header modularity and coverage.

## Important APIs/Data Structures
- Include edges: "Empty.h".
- Declarations and macros visible to tests: namespace MyNamespace.

## Control Flow
- When modularize or a generated translation unit includes this file, preprocessing follows its include directives to build a small dependency graph.

## Dependencies
- The modularize test harness and Clang preprocessing/compilation of header fixtures.
- Local fixture includes: "Empty.h".

## Integration Points
- Integrated from the modularize test fixture tree at `sources/llvm-project/clang-tools-extra/test/modularize/Inputs`.
- As an `Inputs` file, it is excluded from direct lit discovery and used only by executable `.modularize` or related tests.

## Risks
- Small fixture edits can change the intended diagnostic category, especially for coverage, duplicate, guard, and compile-error tests.
- Renaming paths may be as significant as changing contents because modularize diagnostics often mention header names and directory structure.
- Changing include order or include spelling can alter dependency traversal and coverage results.

## Test/Build Signals
- Source size: 3 line(s). Includes=1; extracted declarations/macros=1.
- No direct `RUN` lines are expected for `Inputs` headers; success is observed through modularize lit tests that reference the fixture.
- Build signal is stable modularize diagnostics for missing coverage, duplicate headers, include guards, namespaces, extern blocks, templates, or compile errors depending on the scenario.
