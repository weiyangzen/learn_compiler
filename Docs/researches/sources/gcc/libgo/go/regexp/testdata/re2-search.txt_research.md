# Research: sources/gcc/libgo/go/regexp/testdata/re2-search.txt

## Purpose
This file is a generated RE2 search fixture corpus. The header says it was "built by make log" and the body enumerates input strings, regular expressions, and expected search-match spans. Its role is to provide deterministic search expectations for a consumer that validates RE2-compatible search behavior across multiple anchoring forms and capture layouts.

## Important APIs/Data Structures
There are no callable APIs in this file. The important structure is the line-oriented test format:
- Header comments identifying the dataset and generation date.
- `strings` sections containing quoted input strings.
- `regexps` sections containing quoted patterns.
- Result rows containing semicolon-delimited span lists such as `0-2 1-2;0-2 1-2;...`.
- Explicit no-match markers using `-`.

The repeated four-result layout indicates the consumer compares multiple search modes or execution variants for the same pattern/string pair.

## Control Flow
The file itself has no control flow; it is declarative testdata. A reader is expected to:
1. Read a `strings` block.
2. Read a `regexps` block.
3. Associate each regexp with one or more expected result rows for the active strings.
4. Interpret span tokens as match and submatch offsets.

Because anchored rewrites like `^(?:a)$`, `^(?:a)`, and `(?:a)$` are included alongside the original expression, the consuming test flow likely compares plain search versus start-anchored and end-anchored behavior.

## Dependencies
The file depends on an external parser in the regexp test suite that understands:
- quoted strings with escapes such as `\n`
- section markers like `strings` and `regexps`
- semicolon-separated result vectors
- `-` as the no-match sentinel

Its content is also implicitly tied to RE2 matching semantics, especially around greedy search, anchors, empty matches, and character classes.

## Integration Points
Integration is entirely through test ingestion. The `Regexp.SearchTests` label and the generated nature of the data indicate it feeds a higher-level regexp test harness rather than being consumed directly by production code. It also complements harness-style files such as `testregex.c` by supplying expected answers rather than execution logic.

## Risks
- The format is dense and non-self-describing beyond the initial markers, so parser assumptions are easy to break.
- Generated expectations can drift if the generator changes but this file is not regenerated.
- Empty-match cases such as `a*` and empty strings are subtle and can mask off-by-one or anchoring bugs in consumers.
- Because the file is large and repetitive, manual edits are high risk.

## Test/Build Signals
- The header explicitly marks the file as generated test input, not hand-authored source.
- Coverage includes empty strings, multi-line text, anchored variants, alternation, repetition, and impossible character classes, which signals broad search-semantic regression coverage.
- No standalone build behavior exists; success is determined by an external test harness parsing and matching these expectations.
