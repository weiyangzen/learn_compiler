# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/type-info.h

## Purpose

`type-info.h` describes the C++ view of Flang's generated derived-type metadata. It provides component, binding, procedure pointer, special binding, and type-level records used for allocation, assignment, finalization, and defined I/O.

## Important APIs/Data Structures

Important types are `Binding`, `Value`, `Component`, `ProcPtrComponent`, `SpecialBinding`, and `DerivedType`. Important methods include `Value::GetValue`, component descriptor/size helpers, `SpecialBinding::GetProc`, `DerivedType::GetParentType`, `FindDataComponent`, and `FindSpecialBinding`.

## Control Flow

Generated type-info tables describe names, sizes, LEN/KIND parameters, components, parent relationships, procedure bindings, and special procedures. Runtime code queries this metadata to establish component descriptors, walk components, initialize/finalize storage, and call type-bound or special procedures.

## Dependencies

The header depends on descriptors, terminator checks, common constants, bit population count, optional support, C integer types, and static descriptor layouts matching `__fortran_type_info.f90`.

## Integration Points

Allocation, pointer handling, assignment, work-queue tickets, defined I/O, finalization, and descriptor establishment all rely on these layouts as the runtime ABI for derived types.

## Risks

The C++ layout must stay synchronized with generated Fortran type-info schema. `DerivedType::binding_` is first because generated code treats it like a vtable. Special-binding bitsets and type-bound indexes must remain sorted and accurate.

## Test/Build Signals

Build signals are successful use by derived runtime sources. Tests should cover parent lookup, parameterized derived types, component descriptor creation, special binding lookup, defined assignment/finalization, and CUDA memory-space component metadata.
