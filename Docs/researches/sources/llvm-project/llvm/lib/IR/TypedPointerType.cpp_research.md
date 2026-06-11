# Research: sources/llvm-project/llvm/lib/IR/TypedPointerType.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/TypedPointerType.cpp`
Purpose: implements uniqued typed pointer types.

Important symbols/configuration:
- `TypedPointerType::get(Type *EltTy, unsigned AddressSpace)`: context-uniqued factory keyed by pointee type plus address space.
- Constructor stores pointee in `ContainedTys` and address space in subclass data.
- `isValidElementType`: forbids `void`, `label`, `metadata`, `token`, `x86_amx`.

Dependencies:
- `LLVMContextImpl` uniquing table `ASTypedPointerTypes`.
- `llvm/IR/TypedPointerType.h`.

Integration role:
- Provides the representation for typed pointers in this codebase, though other files show the broader IR strongly prefers opaque `PointerType` for actual values.

Risks:
- Tension with the rest of IR: `Value.cpp::checkType` asserts values cannot have typed pointer scalar types.
- Validity rules are parallel to `PointerType` and can drift if not maintained consistently.

Study notes:
- Treat this as a type-system artifact with restricted runtime use, not the normal value-carrying pointer representation.
