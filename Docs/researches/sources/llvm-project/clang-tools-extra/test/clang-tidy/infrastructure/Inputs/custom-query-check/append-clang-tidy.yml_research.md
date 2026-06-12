# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure/Inputs/custom-query-check/append-clang-tidy.yml

## Purpose
This file is a clang-tidy infrastructure fixture. YAML fixture consumed by clang-tidy configuration or VFS overlay tests. It is not a standalone checker test; it exists so nearby infrastructure tests can exercise configuration discovery, include handling, VFS overlays, databases, filters, or suppression behavior.

## Important APIs/Data Structures
The important data shape is data keys InheritParentConfig, CustomChecks, Query, Diagnostic, Message, Level. Consumers rely on these exact declarations/configuration entries rather than on runtime code in this file.

Concrete entities observed in this file:
- No substantial local C/C++ API surface; the file is primarily command/config/fixture data.

## Control Flow
Control flow is provided by the parent lit tests that reference this path. During those runs, clang-tidy or helper tools read this fixture as an include, config file, VFS overlay, compilation database, or simple path sentinel; this file itself has no independent `RUN:` line.

Key execution directives:
- No local `RUN:` lines; this is consumed by another test or fixture path.

## Dependencies
Depends on being located at this exact relative path under `Inputs`. Internal dependencies are none declared in the file; external consumers are the infrastructure tests in the adjacent `test/clang-tidy/infrastructure` directory.

## Integration Points
Integration point is file-system based: tests pass `-I`, `-isystem`, `-p`, `-vfsoverlay`, config lookup paths, or direct source paths that resolve to this fixture. Renaming or moving it can break those tests even if the contents still parse.

## Risks
Risks are mostly fixture drift: changing declarations, YAML/JSON structure, include guards, diagnostics-triggering constructs, or even emptiness can invalidate expectations in parent tests. Because many infrastructure tests verify path filtering and lookup behavior, directory placement is part of the contract.

## Test/Build Signals
Test/build signals: 8 line(s), 0 `RUN:` command(s), 0 FileCheck-style directive(s), 0 fix-it expectation marker(s), and 0 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `InheritParentConfig: true`
- `CustomChecks:`
- `- Name: function-decl`
