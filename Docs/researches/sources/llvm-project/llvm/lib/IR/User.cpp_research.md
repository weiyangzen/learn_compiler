# Research: sources/llvm-project/llvm/lib/IR/User.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/User.cpp`
Purpose: implements `User`, the `Value` subclass that owns operands and manages operand storage layouts.

Important symbols/configuration:
- `replaceUsesOfWith`: replaces matching operands, with extra handling for `DbgVariableIntrinsic` location operands.
- Hung-off use management: `allocHungoffUses`, `growHungoffUses`.
- Descriptor support via co-allocated `DescriptorInfo` and `getDescriptor`.
- `isDroppable`: currently true for selected intrinsics like `assume`, `pseudoprobe`, `experimental_noalias_scope_decl`.
- Custom allocation paths:
  - `allocateFixedOperandUser`
  - `operator new` overloads for intrusive operands, intrusive operands + descriptor, and hung-off operands
- Destructor/operator delete logic reconstructs original allocation base depending on storage mode.

Dependencies:
- `Use` storage semantics and `Value`/`Constant` hierarchy.
- Intrinsic classification.
- Operand layout markers (`IntrusiveOperandsAllocMarker`, etc.) from headers.

Integration role:
- Central memory-management layer for all operand-owning IR nodes.
- Supports multiple operand storage strategies to balance compactness and flexibility.

Risks:
- Allocation/destruction logic is highly layout-sensitive.
- Special handling for `ConstantData` in destructor/delete is an important ABI-like memory contract.
- `growHungoffUses` copies raw trailing “extra values” bytes; subclasses depend on this exact convention.

Study notes:
- The critical concept is that `User` instances may embed operands before the object or point to separately allocated operand arrays.
- Debug intrinsic operands are not purely normal operands; replacement logic explicitly reaches into debug location records.
