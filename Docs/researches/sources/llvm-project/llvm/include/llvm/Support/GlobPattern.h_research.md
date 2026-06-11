# Research: sources/llvm-project/llvm/include/llvm/Support/GlobPattern.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/GlobPattern.h`
Purpose: declares a glob matcher supporting `?`, `*`, bracket classes/ranges/negation, optional brace expansion, and escaping.

Important symbols/configuration: `GlobPattern::create` parses a pattern, optionally limiting brace-expanded subpatterns via `MaxSubPatterns`; empty `MaxSubPatterns` disables brace expansion entirely. `match` tests input strings. Fast-path helpers expose `isTrivialMatchAll`, `prefix`, `suffix`, and `longest_substr`. Internal `SubGlobPattern` stores parsed pattern bytes and bracket metadata (`NextOffset`, `Bytes`).

Dependencies/integration: uses `Expected`/`Error` for parse failures, `BitVector` for bracket byte sets, `SmallVector`, and `StringRef`. This is a header declaration only; parsing/matching logic is out of line.

Risks: parsing semantics intentionally differ from shell path globs because `*` matches path separators too. Several edge cases are explicitly invalid (`[]`, `{}`, `{a}`), and brace nesting is unsupported. Callers must choose whether brace expansion is enabled and bound expansion count to avoid blowups.

Study notes: the fast helpers suggest the implementation optimizes around plain prefix/suffix and literal substrings before full matching. The bracket representation implies character-class matching is byte-oriented.
