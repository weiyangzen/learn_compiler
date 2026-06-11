# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/WholeProgramDevirt.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/WholeProgramDevirt.h`
- Purpose: interface for whole-program devirtualization plus several unit-testable helper data structures for vtable-adjacent constant packing.
- Important symbols: namespace `wholeprogramdevirt` types `AccumBitVector`, `VTableBits`, `TypeMemberInfo`, `VirtualCallTarget`, helper functions `findLowestOffset`, `setBeforeReturnValues`, `setAfterReturnValues`; pass `WholeProgramDevirtPass`; top-level visibility/update/index APIs.
- Dependencies/integration: module pass and summary-index APIs both exist; heavily tied to type metadata, vtable layout, visibility, and LTO/export tracking.
- Risks/study notes: highly ABI/layout-sensitive. The helper structs reveal how constant return values are stored before/after vtables for virtual constant propagation, including endian-specific handling and address-point-relative accounting.
