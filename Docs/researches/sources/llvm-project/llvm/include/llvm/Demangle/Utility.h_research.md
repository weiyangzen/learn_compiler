# Research: sources/llvm-project/llvm/include/llvm/Demangle/Utility.h

Source group: `group-006189-3d9d132520a2`
Grouped report: `Docs/researches/groups/group-006189-3d9d132520a2_research.md`

## `sources/llvm-project/llvm/include/llvm/Demangle/Utility.h`
- Purpose: shared low-level support for demangler output and temporary state overrides.
- Important symbols/configuration: `OutputBuffer` manages a growable raw buffer, append/prepend/insert operations, numeric formatting, and printing hooks; `CurrentPackIndex`/`CurrentPackMax` carry parameter-pack expansion state; `TemplateTracker` tracks parentheses while printing template arguments; `ScopedOverride<T>` is the generic RAII state-swap helper used heavily in parsing and printing.
- Dependencies: `DemangleConfig.h`, standard headers for arrays, memory ops, limits, and views; it forward-declares `Node` and expects node-specific `printLeft/printRight` behavior elsewhere.
- Integration role: both demanglers share this printer infrastructure. Itanium nodes call `printLeft/printRight` directly through it, and Microsoft nodes reuse the same `OutputBuffer` for final formatting.
- Risks: manual `realloc`-based storage means no automatic null termination or ownership safety; insertion/deletion notifications matter for subclasses overriding buffer bookkeeping; signed integer output goes through `std::abs`, which deserves scrutiny around extreme negative values.
- Study notes: understand `printOpen/printClose` and the template-paren tracker before reading expression printers in `ItaniumDemangle.h`; many formatting corner cases depend on that state, not only on AST structure.
