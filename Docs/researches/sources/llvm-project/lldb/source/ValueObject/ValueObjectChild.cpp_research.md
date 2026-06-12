# Research: sources/llvm-project/lldb/source/ValueObject/ValueObjectChild.cpp

## Purpose

`ValueObjectChild.cpp` implements `ValueObjectChild`, the concrete `ValueObject` used for normal children, base classes, dereferenced pointees, synthetic array members, bitfield children, and children-at-offset. It computes a child value from parent storage, byte offsets, bitfield metadata, and compiler type information.

## Important APIs/Data Structures

- The constructor captures child compiler type, name, byte size/offset, bitfield bit size/offset, base-class flag, dereference-of-parent flag, child address type, and language flags.
- `CalculateNumChildren`, `GetTypeName`, `GetQualifiedTypeName`, and `GetDisplayTypeName` use the child compiler type, with bitfield width appended to type names.
- `CanUpdateWithInvalidExecutionContext` walks the parent chain to reuse an ancestor's policy when possible.
- `UpdateValue` is the core implementation. It updates the parent, derives this child's `Value`, adjusts for pointer/reference/address semantics, handles bitfield window correction, reads data, and sets errors.
- `IsInScope` delegates to the root object.

## Control Flow

On update, the child clears its error and invalidates itself. It asks the parent to update, then copies the parent's scalar and value type while setting its own compiler type. If the parent should be treated as an address, the child converts the scalar into a file/load/host/scalar address according to the parent's child-address type and process liveness. Address-backed children add `m_byte_offset` to the parent address; scalar-backed children extract the child bit window from the parent scalar. If the child type has a value, the selected `Value` is materialized into `m_data`; otherwise the update succeeds with no data read.

## Dependencies

This file depends on `ValueObjectChild.h`, `Value`, `CompilerType`, `ExecutionContext`, `Process`, `Flags`, `Scalar`, `Status`, and LLDB forward declarations. It relies on parent `ValueObject` APIs for update, type info, pointer value, child address type, module, root, and execution context.

## Integration Points

`ValueObject.cpp` creates `ValueObjectChild` from `CreateChildAtIndex`, `CreateSyntheticArrayMember`, `GetSyntheticBitFieldChild`, `GetSyntheticChildAtOffset`, `GetSyntheticBase`, and `Dereference`. `DILEval.cpp` reaches these children through member access, array subscript, pointer dereference, and bitfield extraction. Constant-result child subclasses inherit this behavior and add live-address helper delegation.

## Risks

Bitfield handling mutates `m_byte_offset` and `m_bitfield_bit_offset` when a bitfield overhangs its nominal storage window. Because these are member fields, repeated updates need scrutiny for cumulative adjustment. Address interpretation depends on parent address type and process liveness; stale process state can switch file/load behavior. Null and invalid parent addresses are hard errors. For base classes of instance pointers, the code may use the parent's value instead of the child value when materializing data, so changes around `is_instance_ptr_base` can affect inheritance display.

## Test/Build Signals

Within the listed files, build signals are the constructor shape used repeatedly by `ValueObject.cpp` and inherited by `ValueObjectConstResultChild.cpp`. Behavioral checks should cover parent update failure, null parent, scalar child extraction, address-backed child offsetting, bitfield size/offset handling, base-class children, dereference-of-parent children, and correct `IsInScope` behavior through the root object.
