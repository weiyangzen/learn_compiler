# Research: sources/llvm-project/clang-tools-extra/clangd/FuzzyMatch.h

## Purpose
This header declares clangd's approximate identifier matching interface and the word-segmentation model used by the matcher. It exposes a small, allocation-conscious API for repeatedly scoring many candidate words against one query pattern.

## Important APIs/data structures
- `CharType` classifies bytes as `Empty`, `Lower`, `Upper`, or `Punctuation`.
- `CharRole` marks each byte as `Head`, `Tail`, `Separator`, or `Unknown` within segmented identifiers.
- `calculateRoles(StringRef, MutableArrayRef<CharRole>)` fills caller-provided role storage and returns a bitset of observed character types.
- `FuzzyMatcher` stores bounded pattern/word arrays, lowercase copies, segmentation roles, type sets, and a 3D DP score table.
- `FuzzyMatcher::match()` returns `std::optional<float>` so non-matches are distinct from low-quality matches.
- `dumpLast(raw_ostream&)` exposes the previous match's internal alignment for diagnostics.

## Control flow
Users construct a `FuzzyMatcher` once per query pattern. The constructor precomputes pattern-derived state and DP boundaries. Each `match()` call copies and preprocesses a new candidate word, fills the score graph, and returns a normalized score. The private helpers separate initialization, graph construction, match admissibility, skip penalties, and match bonuses.

## Dependencies
The header uses LLVM support types (`ArrayRef`, `MutableArrayRef`, `SmallString`, `StringRef`, `raw_ostream`) and standard `std::optional`. It is self-contained within `clang::clangd` and does not expose clang AST or index dependencies.

## Integration points
The class is meant for hot ranking paths where one typed pattern is matched against many identifiers without per-call allocations. The segmentation enums are also a contract with tests and any external logic that wants consistent word-boundary behavior with the matcher.

## Risks
The public constants are private but behaviorally important: only 63 pattern bytes and 127 word bytes are considered. The DP table is embedded in each matcher instance, so copying the object would be relatively expensive even though normal usage should avoid it. Consumers must not call `dumpLast()` before a meaningful `match()` if they expect useful word state.

## Test/build signals
Header-level build signals include all downstream code that constructs `FuzzyMatcher`, calls `calculateRoles()`, or serializes debug output. Tests should validate the public role enum behavior and score API semantics rather than reaching into private DP data.
