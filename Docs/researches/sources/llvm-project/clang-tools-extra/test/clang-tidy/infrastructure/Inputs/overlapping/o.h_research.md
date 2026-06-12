# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure/Inputs/overlapping/o.h

## Purpose
This file is a clang-tidy infrastructure fixture. Header or include fixture that supplies declarations, macros, or diagnostics to a clang-tidy infrastructure test. It is not a standalone checker test; it exists so nearby infrastructure tests can exercise configuration discovery, include handling, VFS overlays, databases, filters, or suppression behavior.

## Important APIs/Data Structures
The important data shape is includes "b.h", "a.h". Consumers rely on these exact declarations/configuration entries rather than on runtime code in this file.

Concrete entities observed in this file:
- Includes: "b.h", "a.h".

## Control Flow
Control flow is provided by the parent lit tests that reference this path. During those runs, clang-tidy or helper tools read this fixture as an include, config file, VFS overlay, compilation database, or simple path sentinel; this file itself has no independent `RUN:` line.

Key execution directives:
- No local `RUN:` lines; this is consumed by another test or fixture path.

## Dependencies
Depends on being located at this exact relative path under `Inputs`. Internal dependencies are "b.h", "a.h"; external consumers are the infrastructure tests in the adjacent `test/clang-tidy/infrastructure` directory.

## Integration Points
Integration point is file-system based: tests pass `-I`, `-isystem`, `-p`, `-vfsoverlay`, config lookup paths, or direct source paths that resolve to this fixture. Renaming or moving it can break those tests even if the contents still parse.

## Risks
Risks are mostly fixture drift: changing declarations, YAML/JSON structure, include guards, diagnostics-triggering constructs, or even emptiness can invalidate expectations in parent tests. Because many infrastructure tests verify path filtering and lookup behavior, directory placement is part of the contract.

## Test/Build Signals
Test/build signals: 9 line(s), 0 `RUN:` command(s), 0 FileCheck-style directive(s), 0 fix-it expectation marker(s), and 0 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `// run: clang-tidy -checks=-*,llvm-include-order -header-filter=.* %s \`
- `// run:   -- -isystem %S/Inputs/Headers -I %S/Inputs/overlapping | \`
- `// run:   not grep "note: this fix will not be applied because it overlaps with another fix"`
