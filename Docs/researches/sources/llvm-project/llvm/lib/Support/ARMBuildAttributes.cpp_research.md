# Research: sources/llvm-project/llvm/lib/Support/ARMBuildAttributes.cpp

Source group: `group-006380-356297037217`
Grouped report: `Docs/researches/groups/group-006380-356297037217_research.md`

## `sources/llvm-project/llvm/lib/Support/ARMBuildAttributes.cpp`
- Purpose: defines the static mapping from ARM build attribute numeric tags to printable tag names.
- Important symbols: `tagData[]` lists canonical names and some legacy aliases; `constexpr TagNameMap ARMAttributeTags{tagData};`; `getARMAttributeTags()` exposes the map.
- Dependencies/configuration: depends only on `ARMBuildAttributes.h`.
- Integration role: shared name registry used by ARM attribute parsing/printing code to resolve numeric tags into stable strings.
- Risks: the table must stay in sync with the enum definitions and ARM spec. Legacy aliases mean duplicate numeric tags intentionally exist under multiple names.
- Study notes: this file is data-only; useful mainly as the authoritative visible tag/name inventory for the parser.
