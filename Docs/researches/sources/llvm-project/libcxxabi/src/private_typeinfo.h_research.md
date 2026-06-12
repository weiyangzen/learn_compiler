# Research: sources/llvm-project/libcxxabi/src/private_typeinfo.h

## Purpose
`private_typeinfo.h` declares libc++abi's private RTTI class hierarchy used for exception matching and dynamic-cast graph searches. It mirrors the Itanium C++ ABI type-info shapes and exposes hidden virtual hooks that `private_typeinfo.cpp` implements.

## Important APIs/Data Structures
`__shim_type_info` derives from `std::type_info` and adds the hidden virtual `can_catch(const __shim_type_info *thrown_type, void *&adjustedPtr)`. Specialized subclasses model fundamental, array, function, enum, class, single-inheritance class, virtual/multiple-inheritance class, pointer-base, pointer, and pointer-to-member type information.

`__dynamic_cast_info` is the central traversal state for dynamic casts and class catch matching. It stores the desired destination type, the source static pointer/type, the compiler-provided source-to-destination hint, destination candidates, public/private path state, candidate counts, early-stop booleans, and virtual-base disambiguation data.

`__base_class_type_info` stores a base type and `__offset_flags`, whose masks encode virtual base status, public base status, and shifted base offsets. `__vmi_class_type_info` stores inheritance flags, base count, and a trailing `__base_info` array. `__pbase_type_info` stores pointer qualification/conversion flags and a pointee type; `__pointer_to_member_type_info` also stores the declaring class context.

## Control Flow
The header establishes the polymorphic dispatch surface used by the implementation. For class RTTI, `search_below_dst`, `search_above_dst`, and `has_unambiguous_public_base` form the traversal protocol, while helper methods on `__class_type_info` record static-type hits and discovered base-class matches.

Single-inheritance (`__si_class_type_info`) nodes delegate to one base type, while multiple/virtual-inheritance (`__vmi_class_type_info`) nodes iterate over `__base_info`. Pointer and pointer-to-member nodes share qualification logic through `__pbase_type_info` and refine nested matching through `can_catch_nested`.

## Dependencies
The file includes `__cxxabi_config.h`, `<typeinfo>`, and `<stddef.h>`. It depends on visibility/configuration macros such as `_LIBCXXABI_TYPE_VIS`, `_LIBCXXABI_HIDDEN`, and `_LIBCXXABI_DISABLE_POINTER_FIELD_PROTECTION`.

The declarations depend on ABI-compatible field order and virtual function layout. These types are not ordinary library internals; compiler-emitted RTTI objects and runtime code must agree with the layouts.

## Integration Points
`private_typeinfo.cpp` provides the method definitions and uses every search and catch hook declared here. Compiler-generated RTTI for classes, pointers, functions, arrays, and member pointers is interpreted through these declarations.

The header integrates with exception handling through `can_catch` and with `dynamic_cast` through `__dynamic_cast_info` plus the class search methods. It also acts as the local contract between libc++abi source files and the Itanium ABI type-info structures.

## Risks
Changing field order, enum values, masks, inheritance relationships, visibility, or virtual function declarations can break ABI compatibility with compiler-generated RTTI. The flexible trailing array `__base_info[1]` requires allocation/layout discipline outside this header.

The path-state enum uses plain integral constants, and `__dynamic_cast_info` carries many related fields whose meaning depends on traversal phase. Misinitializing any field can alter ambiguity detection or public-path decisions.

## Test/Build Signals
Build signals include successful compilation of the RTTI implementation and all exception/dynamic-cast tests that instantiate these classes indirectly through compiler-generated type_info. ABI/layout-sensitive testing should include single inheritance, multiple inheritance, virtual bases, diamonds, pointer catches, pointer-to-member catches, incomplete types, and null pointer catches.

Any change to this header should be treated as ABI-sensitive and validated against libc++abi's runtime tests plus representative C++ compiler output that emits these RTTI structures.
