# Research: sources/libabigail/tests/data/test-abidiff/test-namespace-0.xml

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-abidiff/test-namespace-0.xml`
Namespace attribute fixture for ELF variable symbols. It defines four globals `v1`..`v4` with namespace states unset, `this`, `that`, and explicit empty string, mapped to matching `var-decl`s in one C89 `abi-instr`; integration role is testing how namespace metadata participates in symbol comparison. Risk/study note: `namespace=''` and missing `namespace` are intentionally distinct surface forms.
