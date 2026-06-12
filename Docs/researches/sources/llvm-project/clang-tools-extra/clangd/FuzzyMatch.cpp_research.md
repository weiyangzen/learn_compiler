# Research: sources/llvm-project/clang-tools-extra/clangd/FuzzyMatch.cpp

## Purpose
This implementation provides clangd's byte-oriented fuzzy identifier matcher. It scores a query pattern against candidate identifiers so completion and ranking code can distinguish weak subsequence matches from strong segment-aligned matches such as `u_p` against `unique_ptr`.

## Important APIs/data structures
- `FuzzyMatcher::FuzzyMatcher()` truncates and lowercases the pattern, computes pattern segmentation with `calculateRoles()`, and initializes static DP boundary cells.
- `FuzzyMatcher::match()` initializes per-word state, performs a cheap subsequence gate, builds the scoring graph, and returns a normalized score or `std::nullopt`.
- `calculateRoles()` classifies bytes with packed lookup tables and assigns `Head`, `Tail`, or `Separator` roles for identifier segmentation.
- `Scores[MaxPat + 1][MaxWord + 1][2]` is the dynamic-programming table, with separate states for whether the previous word character was matched.
- `dumpLast()` reconstructs the chosen alignment and prints the scoring/segmentation tables for debugging.

## Control flow
Construction stores the bounded pattern, creates `LowPat`, seeds impossible DP states, and records pattern roles/type bits. `match()` calls `init()` to bound/copy/lowercase the candidate word, reject impossible length/subsequence cases, and calculate word roles. `buildGraph()` then fills the DP table by considering skip transitions and match transitions at every pattern/word coordinate. `allowMatch()`, `skipPenalty()`, and `matchBonus()` encode the heuristics: first/gap matches must start strong segments, skipped initial/segment-head characters are penalized, and case/segment/consecutive matches receive bonuses. Final scores are clamped, normalized by pattern length, and doubled for exact-length matches.

## Dependencies
The file depends mainly on LLVM ADTs and support utilities: `StringRef`, `MutableArrayRef`, `SmallString`, `raw_ostream`, and `llvm::format`. It implements the API declared in `FuzzyMatch.h` and uses only local packed tables for character classification rather than locale or Unicode libraries.

## Integration points
`FuzzyMatcher` is a reusable ranking primitive for clangd features that compare many candidate names to one user query, especially code completion and symbol filtering. `calculateRoles()` is public so tests and adjacent ranking logic can inspect the same segmentation behavior. `dumpLast()` supports unit-test/debug workflows when score changes are hard to reason about.

## Risks
The matcher treats strings as bytes and only gives ASCII first-class case behavior; non-ASCII bytes are effectively lowercase and require exact matching. `MaxPat` and `MaxWord` intentionally truncate long inputs, so pathological names or queries may be scored using only prefixes. Ranking quality depends on heuristic constants, and small changes can shift completion ordering broadly. The packed lookup tables are compact but non-obvious, making maintenance error-prone without targeted tests.

## Test/build signals
Useful tests should cover segmentation for camelCase, underscores, punctuation, all-uppercase acronyms, digits, empty inputs, exact matches, forbidden tail matches, truncation boundaries, and `dumpLast()` alignment. Build signals are ordinary clangd unit builds; failures are likely compile-time if table/API types drift, and behavior regressions surface in fuzzy-match or completion-ranking tests.
