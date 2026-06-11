# Research: sources/llvm-project/llvm/lib/TableGen/StringMatcher.cpp

Source group: `group-006396-ec7df90b0588`
Grouped report: `Docs/researches/groups/group-006396-ec7df90b0588_research.md`

## `sources/llvm-project/llvm/lib/TableGen/StringMatcher.cpp`
This is a code generator that emits C++ string-matching logic from a set of `(key, action-code)` pairs.

- Purpose: synthesize efficient nested `switch`/`memcmp` matcher code over a known string set.
- Important symbols/configuration:
  - `FindFirstNonCommonLetter()` finds the first character position where a same-length bucket diverges.
  - `StringMatcher::EmitStringMatcherForChar()` recursively emits per-character matching logic.
  - `StringMatcher::Emit()` groups input strings by length, emits a top-level `switch` on `.size()`, then delegates per bucket.
  - `IgnoreDuplicates` controls whether duplicate keys are fatal once a full-key match is reached.
  - `StrVariableName` and `OS` are the key output parameters used implicitly by the class.
- Dependencies:
  - Pure codegen utility using `raw_ostream`, STL/ADT helpers, and `report_fatal_error`.
  - Generated code assumes access to `memcmp` and an indexable string-like variable named by `StrVariableName`.
- Integration role:
  - Used by TableGen backends to emit specialized matchers rather than doing runtime map lookups.
  - Output is C++ source, not an interpreted matcher.
- Risks:
  - Emission does not robustly escape arbitrary chars/strings; comments note FIXME/TODO around general escaping.
  - Duplicate keys are only detected at the terminal emit point.
  - Generated code assumes all earlier length/character guards make later indexing safe.
  - Embedded action code is inserted line-by-line with indentation but otherwise trusted verbatim.
- Study notes:
  - The algorithm is length partitioning first, then trie-like branching by character.
  - The “single bucket” fast path collapses common prefixes into one `if` or `memcmp`, reducing emitted nesting.
