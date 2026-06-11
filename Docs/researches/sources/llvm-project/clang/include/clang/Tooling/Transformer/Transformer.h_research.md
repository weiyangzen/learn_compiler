# Research: sources/llvm-project/clang/include/clang/Tooling/Transformer/Transformer.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/Transformer.h`
- Purpose: runtime engine that binds `RewriteRule`s to `MatchFinder` callbacks and turns rule edits into `AtomicChange`s.
- Important symbols: type-erased `detail::TransformerImpl`, `TransformerResult<T>`, `Transformer`, `registerMatchers`, `run`, `detail::WithMetadataImpl`, `convertToAtomicChanges`, `populateMetadata`.
- Dependencies: AST matchers, `AtomicChange`, `RewriteRule`, LLVM error handling.
- Integration role: execution adapter from declarative Transformer rules into clang matcher traversal and change emission.
- Risks/study notes: empty-edit matches are skipped only for `void` metadata; metadata-bearing rules still fire. Overlapping edits surface as conversion errors, not silent merges.
