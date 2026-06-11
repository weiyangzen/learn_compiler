# Research: sources/llvm-project/llvm/include/llvm/IR/ModuleSlotTracker.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ModuleSlotTracker.h`
- Purpose: Declares a wrapper for `SlotTracker` that manages slot-numbering state for IR/metadata printing.
- Important symbols/configuration:
  - `AbstractSlotTrackerStorage` is an abstraction layer for metadata-slot creation/lookup and next-slot allocation.
  - `ModuleSlotTracker` can wrap a prebuilt `SlotTracker` or lazily create one from a `Module`.
  - Maintains current module/function, optional owned storage, and flags controlling lazy creation and whether all metadata should be initialized.
  - `incorporateFunction` swaps the active function scope; `getLocalSlot` queries local value numbering.
  - Two hook setters allow external processing during module/function slot tracking.
  - `collectMDNodes` gathers metadata nodes in a slot range.
- Dependencies: `Module`, `Function`, `SlotTracker`, `Value`, `MDNode`, `std::function`, `std::unique_ptr`.
- Integration role: Shared infrastructure for stable textual IR printing, especially when multiple printers need consistent metadata/value slot numbering.
- Risks:
  - Header warns that if IR changes underneath the tracker, output may degrade to `<badref>` or incorrect slot numbers.
  - Correctness depends on incorporating the right function before querying local slots.
- Study notes: This is a printing/serialization support class, not a semantic IR component. Track how `AsmWriter` uses it to understand slot assignment timing.
