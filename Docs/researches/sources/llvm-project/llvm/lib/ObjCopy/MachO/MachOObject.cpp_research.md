# Research: sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOObject.cpp

Source group: `group-006365-e54099ea5cc3`
Grouped report: `Docs/researches/groups/group-006365-e54099ea5cc3_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOObject.cpp`
- Purpose: implementation of the Mach-O in-memory object model’s mutating operations: section naming, symbol-table edits, load-command indexing, section removal, and new-segment creation.
- Important symbols/config:
  - `Section` constructors build `CanonicalName`.
  - `SymbolTable::updateSymbols` reorders symbols into Mach-O-required groups: local, defined external, undefined external.
  - `Object::updateLoadCommandIndexes` refreshes cached indices for important load commands.
  - `Object::removeSections` rewrites section indices, removes dead symbols, and rejects removals that would break relocation references.
  - `Object::addSegment` uses `nextAvailableSegmentAddress()` and `constructSegment`.
- Dependencies/integration:
  - Implements declarations from `MachOObject.h`.
  - `MachOObjcopy.cpp` depends on these mutation primitives; `MachOLayoutBuilder` depends on the resulting object graph being internally consistent.
- ABI/binary-tooling details:
  - Segment name extraction handles non-null-terminated Mach-O fixed-size name fields.
  - Section removal updates symbol `n_sect` values after renumbering.
  - New segments default to RWX protections in `constructSegment`.
- Risks:
  - Removal safety checks only guard relocations against dead section-defined symbols; other semantic dependencies are not modeled here.
  - `nextAvailableSegmentAddress()` is a simple max-over-segments policy.
  - Segment creation assumes caller has already validated name length.
- Study notes:
  - `updateLoadCommandIndexes()` is essential after any load-command insertion/removal.
  - The symbol-table reorder in `updateSymbols` is a Mach-O format invariant, not just a cosmetic sort.
