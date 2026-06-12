# Research: sources/llvm-project/flang-rt/lib/runtime/type-info.cpp

## Purpose

`type-info.cpp` implements runtime operations over derived-type metadata: resolving type parameter values, computing component sizes and shapes, establishing component descriptors, creating pointer descriptors, finding inherited data components, and dumping type metadata for diagnostics.

## Important APIs/Data Structures

- `typeInfo::Value` represents explicit, deferred, or length-parameter-derived metadata values.
- `typeInfo::Component` describes a data, pointer, allocatable, or automatic component, including category, kind, rank, bounds, offset, memory space, and derived type.
- `typeInfo::DerivedType` describes a runtime derived type, including name, size, parent flag, components, bindings, and special procedures.
- `SpecialBinding` records defined assignment, I/O, and finalization procedure metadata.
- Key methods include `Value::GetValue`, `Component::GetElementByteSize`, `GetElements`, `SizeInBytes`, `EstablishDescriptor`, `CreatePointerDescriptor`, `DerivedType::GetParentType`, and `FindDataComponent`.

## Control Flow

Value resolution returns explicit values directly, reads length parameters from a descriptor addendum for `LenParameter`, or returns no value for deferred/unavailable cases.

Component sizing first determines element byte size from category/kind, character length values, or derived type size. Ranked data components multiply extents computed from bound-value pairs. Non-data descriptor components use descriptor-size calculations instead.

`EstablishDescriptor` chooses CFI attribute from component genre, selects allocator index from memory space, establishes a descriptor for character, derived, or intrinsic type, and fills explicit bounds and byte strides for non-pointer/non-allocatable ranked data.

`CreatePointerDescriptor` establishes a descriptor, adds component and optional subscript byte offsets to the container base address, and marks the result as a pointer.

`FindDataComponent` scans the component descriptor by name and recursively searches parent type metadata when not found locally. Dump methods print raw metadata and nested descriptors for debugging.

## Dependencies

- `flang-rt/runtime/type-info.h` declares metadata layouts.
- `Descriptor`, `DescriptorAddendum`, `Dimension`, and descriptor establishment APIs are central.
- `Terminator`, `RUNTIME_CHECK`, and runtime `memcmp` enforce metadata assumptions.
- `<cstdio>` is used by diagnostic dump routines.

## Integration Points

- Polymorphic descriptor handling uses derived-type metadata and length parameters to establish dynamic component descriptors.
- Component pointer descriptors support runtime access to subobjects and array elements inside derived-type containers.
- `FindDataComponent` enables name-based component lookup across inheritance chains.
- Dump routines support debugging descriptor/type metadata produced by lowering.

## Risks

- Metadata integrity is assumed; bad component descriptors or bound arrays can cause internal checks or invalid memory access.
- `GetElements` multiplies extents without explicit overflow checks.
- `CreatePointerDescriptor` computes offsets using unsigned size conversion and descriptor subscript offsets; incorrect metadata can point outside the container.
- Parent lookup assumes the first component descriptor entry represents the parent component when `hasParent_` is true.
- Dump routines read fixed raw byte ranges and are diagnostic-only; they should not be treated as stable serialization.

## Test/Build Signals

- Tests should cover explicit and length-parameter values, character length computation, derived component sizing, ranked bounds, and memory-space allocator selection.
- Pointer descriptor tests should verify offsets for scalar and array components.
- Inheritance tests should validate local and parent component lookup by name.
- Diagnostic dump tests can smoke-test formatting but should avoid brittle full-output comparisons.
