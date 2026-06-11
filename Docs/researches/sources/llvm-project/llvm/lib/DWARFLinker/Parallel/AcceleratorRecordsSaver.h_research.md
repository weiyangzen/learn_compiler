# Research: sources/llvm-project/llvm/lib/DWARFLinker/Parallel/AcceleratorRecordsSaver.h

Source group: `group-006318-d7f8f6082883`
Grouped report: `Docs/researches/groups/group-006318-d7f8f6082883_research.md`

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/AcceleratorRecordsSaver.h`
- Declares the parallel accelerator-record collection helper and documents its split handling for output compile units versus artificial type units.
- Important pieces: overloaded constructors taking `CompileUnit*` or `TypeUnit*`, `save`, the protected `save*Record` helpers, and `getDefiningParentOutOffset`.
- `OutUnit` is stored as `CompileUnit::OutputUnitVariantPtr`, so callers can use one interface across both output-unit kinds.
- Integration role: this is the narrow API surface used by the parallel cloning path to accumulate accelerator metadata without directly coupling cloning code to unit-internal storage details.
- Risk/study note: the header’s comment on `getDefiningParentOutOffset` is important because it codifies classic-compatible one-level parent lookup rather than “best surviving ancestor” lookup.
