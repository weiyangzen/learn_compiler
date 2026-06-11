# Research: sources/llvm-project/clang/include/clang/Tooling/Transformer/Stencil.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/Stencil.h`
- Purpose: code-generation abstraction for producing source fragments or diagnostics from matcher bindings.
- Important symbols: `StencilInterface`, `Stencil`, `cat/catVector`, `expression`, `deref`, `maybeDeref`, `addressOf`, `maybeAddressOf`, `access`, `ifBound`, `selectBound`, `run`, `describe`, `dPrint`.
- Dependencies: AST matcher/result types, `MatchComputation`, `RangeSelector`.
- Integration role: the text-generation half of Transformer rules, feeding `TextGenerator`/replacement construction.
- Risks/study notes: implemented as shared immutable polymorphic objects for cheap copying. `describe` and `dPrint` serve different audiences: user-facing diagnostics vs. debug-oriented printing.
