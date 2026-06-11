# Research: sources/llvm-project/clang/lib/Tooling/Transformer/Transformer.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/lib/Tooling/Transformer/Transformer.cpp`
- Purpose: thin runtime adapter that registers rule matchers and converts logical edits into `AtomicChange` groups per file.
- Important symbols: `TransformerImpl::onMatch`, `TransformerImpl::convertToAtomicChanges`, `Transformer::registerMatchers`, `Transformer::run`.
- Dependencies/integration: bridges `transformer::Edit` with `clang::tooling::AtomicChange`; uses `SourceManager` file IDs to coalesce edits by file.
- Risks/study notes: `convertToAtomicChanges` anchors each file’s change on the first encountered edit and preserves `Metadata`; add-include edits bypass textual replacement and use `AtomicChange::addHeader`.
