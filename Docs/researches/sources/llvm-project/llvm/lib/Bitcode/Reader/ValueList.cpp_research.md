# Research: sources/llvm-project/llvm/lib/Bitcode/Reader/ValueList.cpp

Source group: `group-006265-927ae95403c2`
Grouped report: `Docs/researches/groups/group-006265-927ae95403c2_research.md`

## `sources/llvm-project/llvm/lib/Bitcode/Reader/ValueList.cpp`
- Purpose: implements forward-reference management for serialized LLVM `Value`s during bitcode reading.
- `assignValue()` either appends a new value, fills a previously empty slot, or resolves a forward declaration by RAUW’ing uses of the placeholder and deleting it.
- `getValueFwdRef()` is the main lookup path.
  It bounds-checks against `RefsUpperBound`, resizes the table on demand, validates type consistency, asks `MaterializeValueFn` to realize already-known lazy values, and creates `Argument` placeholders for unresolved forward refs.
- Type safety is enforced when a slot is already populated: mismatched requested type returns `nullptr`, and assigning a real value to a placeholder with a different type returns an `illegal_byte_sequence` error.
- Dependencies are LLVM IR value classes plus `Expected`/`Error`; no metadata logic lives here beyond being used by metadata/value readers elsewhere.
- Integration role: this is the value-side analogue to metadata forward-ref tracking, and `MetadataLoader.cpp` calls into it whenever metadata records embed SSA values/constants.
- Risks:
  placeholder values are raw `Argument` objects, so correctness depends on later RAUW/delete sequencing;
  materialization errors from `MaterializeValueFn` are consumed and collapsed to `nullptr`, which hides specific failure causes at this layer.
- Study note: read this together with `ValueList.h` and the metadata reader’s `getValueFwdRef()` wrapper to see how unsupported old constant expressions are converted to poison metadata.
