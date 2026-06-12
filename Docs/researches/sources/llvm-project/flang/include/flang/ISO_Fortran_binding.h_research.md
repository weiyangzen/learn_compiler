# Research: sources/llvm-project/flang/include/flang/ISO_Fortran_binding.h

## Purpose
This header exposes Flang's C/C++ binding interface for Fortran descriptors as described by Fortran 2018 subclause 18.5. It defines CFI constants, descriptor layouts, rank/type/attribute types, error codes, and runtime entry point declarations.

## Important APIs/Data Structures
Key definitions include `CFI_VERSION`, `CFI_MAX_RANK`, `CFI_rank_t`, `CFI_index_t`, `CFI_attribute_t`, `CFI_type_t`, many `CFI_type_*` macros, `CFI_dim_t`, `CFI_cdesc_t`, and `CFI_CDESC_T(rank)`. Runtime APIs include `CFI_address`, `CFI_allocate`, `CFI_deallocate`, `CFI_establish`, `CFI_is_contiguous`, `CFI_section`, `CFI_select_part`, and `CFI_setpointer`.

## Control Flow
C and C++ inclusion paths differ. In plain C, `CFI_cdesc_t` uses a flexible array member. In C++, `cfi_internal::FlexibleArray` and `CdescStorage<rank>` emulate flexible descriptor storage. Runtime functions operate on established descriptors for address calculation, allocation, deallocation, slicing, part selection, contiguity, and pointer assignment.

## Dependencies
The header includes `<stddef.h>` unless wrapped by `FORTRAN_COMMON_ISO_FORTRAN_BINDING_WRAPPER_H_`. It uses wrapper-provided namespace and `RT_API_ATTRS` macros when included inside compiler/runtime implementation.

## Integration Points
C interoperability code, runtime descriptor manipulation, generated code, and tests include this header to share descriptor ABI definitions. The descriptor `extra` byte encodes addendum presence and allocator selection, tying this ABI to runtime allocation behavior.

## Risks
Descriptor layout is ABI-sensitive: header member order, flexible array emulation, rank limits, type code values, and error codes must remain compatible with runtime implementation and external C clients. `CFI_MAX_RANK` can be overridden, so code must not assume only the default. C++ emulation relies on careful storage allocation outside `FlexibleArray` itself.

## Test/Build Signals
ABI tests should validate descriptor size/layout for ranks, C and C++ inclusion, type/attribute macros, and runtime API behavior. Interoperability tests should cover allocation, sectioning, pointer setting, contiguity checks, and address calculation.
