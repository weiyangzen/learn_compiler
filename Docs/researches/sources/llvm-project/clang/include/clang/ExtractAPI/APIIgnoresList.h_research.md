# Research: sources/llvm-project/clang/include/clang/ExtractAPI/APIIgnoresList.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/ExtractAPI/APIIgnoresList.h`
Purpose: defines ignore-list loading and lookup for symbol names that should be excluded during ExtractAPI serialization.

Important symbols/configuration:
- `IgnoresFileNotFound` is a typed LLVM error carrying the missing path.
- `APIIgnoresList::create` builds an ignore list from multiple file paths using `FileManager`.
- Internal storage keeps both parsed `SymbolsToIgnore` and owning `MemoryBuffer`s so `StringRef`s remain valid.
- `shouldIgnore(StringRef SymbolName)` is the query surface.

Dependencies:
- Uses `clang::FileManager`, LLVM `Expected`/`ErrorInfo`, `MemoryBuffer`, and `SmallVector`.

Integration role:
- Consumed by `ExtractAPIActionBase` and `SymbolGraphSerializer` to suppress symbols without mutating the collected `APISet`.

Risks:
- Match key is symbol name, not USR, so collisions across scopes/modules are possible by design.
- Validity of `StringRef` entries depends on retaining the `Buffers` vector.

Study notes:
- This file is mostly API shape; parsing rules are only hinted at by “new line separated list”.
