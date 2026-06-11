# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/UDTLayout.cpp

Source group: `group-006329-ce646631d2e1`
Grouped report: `Docs/researches/groups/group-006329-ce646631d2e1_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/UDTLayout.cpp`
Purpose: computes structural layout views for PDB user-defined types, including bases, data members, vtables, vbptrs, used-byte maps, and padding metrics. Key pieces are `LayoutItemBase` and subclasses (`DataMemberLayoutItem`, `VBPtrLayoutItem`, `VTableLayoutItem`, `BaseClassLayout`), `UDTLayoutBase::initializeChildren`, `addChildToLayout`, and padding helpers like `tailPadding()`/`deepPaddingSize()`. Integration: this is the heavy PDB-side ABI/layout analysis layer, consuming typed PDB symbols and raw type sizes to build recursive class-layout models. Risks/study: ordering rules are subtle, only one vtable is assumed, some helper paths dereference resolved type symbols without null checks, and virtual-base elision/placement depends on top-level vs nested layout context.
