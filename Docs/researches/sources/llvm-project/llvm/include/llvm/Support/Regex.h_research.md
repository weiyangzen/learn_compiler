# Research: sources/llvm-project/llvm/include/llvm/Support/Regex.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Regex.h`
- Purpose: LLVM’s POSIX-style regex wrapper with matching, capture extraction, substitution, literal detection, and escaping helpers.
- Key symbols: `Regex`, bitmask enum `RegexFlags`, constructors, `isValid`, `getNumMatches`, `match`, `sub`, static `isLiteralERE`, static `escape`.
- Dependencies/integration/risk: wraps opaque `llvm_regex* preg`; supports embedded NULs and both ERE/BRE, with extended backreference support. Risks: compiled regex owns non-copyable state, error reporting is mixed between `isValid`, match-time error strings, and substitution-time error strings.
