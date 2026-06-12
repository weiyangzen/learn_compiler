# Research: sources/gcc/libgo/go/embed/internal/embedtest/testdata/-not-hidden/fortune.txt

## Purpose
This fixture verifies that a directory name beginning with `-` is treated as ordinary visible content by embed tests. It helps distinguish actual hidden-file rules from unrelated unusual path names.

## Important APIs/Data Structures
The payload is a short terminal-warning style text block. The important "structure" is the path itself: `-not-hidden/fortune.txt` should not be filtered as hidden content despite the unusual leading dash.

## Control Flow
There is no execution flow in the file. Embed tests either include or exclude it based on path-matching rules and then compare its bytes if it is present in the embedded result set.

## Dependencies
It depends on the embed test harness using directory-based selection patterns and visibility checks. There are no language-level dependencies within the file.

## Integration Points
It integrates with hidden-file test cases alongside `.hidden` and `_hidden` directories. The content is less important than proving that only dot/underscore hiding rules apply, not arbitrary punctuation prefixes.

## Risks
If a test accidentally normalizes or shells out on file names, leading `-` can be misinterpreted as an option rather than a path. Content edits are a secondary risk; the primary risk is misunderstanding the path semantics this fixture is meant to preserve.

## Test/Build Signals
The directory name itself is the clearest test signal. Its location among other visibility-oriented fixtures indicates it is used to exercise embed path filtering rather than content decoding.
