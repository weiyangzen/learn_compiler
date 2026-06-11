# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/AtomicChange.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/AtomicChange.h`
- Groups related edits as an all-or-nothing refactoring unit: keying, replacements, header insertions/removals, metadata, YAML conversion, and error marking.
- Important APIs are `replace`, `insert` (with insertion-order conflict handling), `addHeader`, `removeHeader`, and `applyAtomicChanges`; `ApplyChangesSpec` controls cleanup and formatting policy.
- Integration/risk: `AtomicChange` is the transport unit for many refactoring rules. Conflict handling delegates to `Replacements`, while metadata is deliberately non-semantic and ignored during source application.
