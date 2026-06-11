# Research: sources/llvm-project/clang/include/clang/Edit/EditsReceiver.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/Edit/EditsReceiver.h`
Purpose: minimal callback interface for consuming finalized rewrites.

Important symbols/configuration:
- Pure virtual `insert(SourceLocation, StringRef)` and `replace(CharSourceRange, StringRef)`.
- Default `remove(CharSourceRange)` is specified to delegate to `replace(..., "")`.

Dependencies:
- Only depends on Clang source range/location types and `StringRef`.

Integration role:
- `EditedSource::applyRewrites` can target any implementation of this interface, decoupling rewrite computation from output policy.

Risks:
- The abstraction is intentionally small; receivers must define their own ordering/conflict assumptions.
- `remove` being sugar over `replace` means receivers that special-case removals need to override it explicitly.

Study notes:
- Good seam for tests or alternative rewrite backends.
- Header comment title is stale (`EditedSource.h`), a tiny maintenance smell.
