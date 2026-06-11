# Research: sources/llvm-project/llvm/lib/ObjCopy/CommonConfig.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/CommonConfig.cpp`
- Purpose: implements pattern parsing for shared objcopy options.
- Important symbols: `NameOrPattern::create`, `MatchStyle::{Literal,Wildcard,Regex}`.
- Dependencies/integration: uses `GlobPattern`, `Regex`, and an error callback to downgrade bad globs into literals when desired.
- Risks/study notes: wildcard patterns may start with `!` to express negative matches. Regex patterns are normalized to full-string matches by adding `^...$` unless already present.
