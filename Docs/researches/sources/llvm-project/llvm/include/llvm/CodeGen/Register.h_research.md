# Research: sources/llvm-project/llvm/include/llvm/CodeGen/Register.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/Register.h`
Defines LLVM’s value-type wrapper for physical registers, virtual registers, and stack-slot sentinels. Important symbols are `Register`, namespace layout constants (`StackSlotZero`, `VirtualRegFlag`), conversions (`index2VirtReg`, `index2StackSlot`, `virtRegIndex`, `stackSlotIndex`, `asMCReg`), `DenseMapInfo<Register>`, and `VirtRegOrUnit`; dependencies are `MCRegister` and math helpers. Integration role: foundational ABI type used across CodeGen instead of raw integers. Risks/study notes: sentinel/range encoding is subtle, `asMCReg()` assumes prior physical-validation, and stack slots share the `Register` domain, so misuse can silently cross abstractions.
