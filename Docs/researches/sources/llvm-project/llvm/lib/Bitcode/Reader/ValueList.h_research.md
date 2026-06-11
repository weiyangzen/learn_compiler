# Research: sources/llvm-project/llvm/lib/Bitcode/Reader/ValueList.h

Source group: `group-006265-927ae95403c2`
Grouped report: `Docs/researches/groups/group-006265-927ae95403c2_research.md`

## `sources/llvm-project/llvm/lib/Bitcode/Reader/ValueList.h`
- Declares `BitcodeReaderValueList`, a compact table mapping serialized value IDs to `(WeakTrackingVH, TypeID)` pairs.
- Important state:
  `ValuePtrs` stores entries while allowing referenced values to be deleted safely via `WeakTrackingVH`;
  `RefsUpperBound` caps legal forward references;
  `MaterializeValueFn` is a caller-supplied callback for on-demand value materialization.
- Public API is intentionally vector-like for reader convenience: `size`, `resize`, `push_back`, `clear`, `back`, `pop_back`, `empty`, `shrinkTo`, `operator[]`, and `getTypeID`.
- Reader-specific mutators are `replaceValueWithoutRAUW()`, `getValueFwdRef()`, and `assignValue()`.
  `replaceValueWithoutRAUW()` is notable because it bypasses use-rewriting and should only be safe when callers understand existing references.
- Integration role: central ID-to-value store shared by bitcode reader code that resolves forward refs before full IR materialization.
- Risk/study note: because the API mixes vector semantics with ownership-sensitive IR placeholder handling, callers must preserve the intended lifecycle; `shrinkTo()` and replacement helpers assume no unresolved structural invariants remain.
