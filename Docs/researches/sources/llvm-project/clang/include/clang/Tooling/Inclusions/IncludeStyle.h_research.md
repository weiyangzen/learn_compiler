# Research: sources/llvm-project/clang/include/clang/Tooling/Inclusions/IncludeStyle.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Inclusions/IncludeStyle.h`
- Data model for include sorting/grouping policy used by tooling and formatting integrations.
- Important configuration fields are `IncludeBlocks`, regex-based `IncludeCategories`, `IncludeIsMainRegex`, `IncludeIsMainSourceRegex`, and `MainIncludeChar`; YAML traits are declared for config ingestion.
- ABI/config note: this header is effectively schema for include-style config, so field stability and enum spellings matter to serialized configs.
