# Research: sources/llvm-project/flang-rt/lib/runtime/ISO_Fortran_binding.cpp

## Purpose

`ISO_Fortran_binding.cpp` implements the Fortran 2018 ISO C descriptor interoperability API.

## Important APIs/Data Structures

Exported APIs include `CFI_address`, `CFI_allocate`, `CFI_deallocate`, `CFI_establish`, `CFI_is_contiguous`, `CFI_section`, `CFI_select_part`, and `CFI_setpointer`.

## Control Flow

Each entry validates descriptor version, attribute, rank, type, element length, base address, bounds, and assumed-size constraints as required. Allocation establishes bounds/strides and allocates payload; section and select-part shift base addresses and dimensions; setpointer aliases source descriptor state.

## Dependencies

It depends on `ISO_Fortran_util.h`, runtime descriptors, `Terminator`, `TypeCode`, CFI wrapper definitions, pointer payload validation, and C allocation/free.

## Integration Points

C and Fortran interoperability code uses these functions through `ISO_Fortran_binding.h`; runtime descriptors must remain layout-compatible with public `CFI_cdesc_t`.

## Risks

CFI status values and validation order are externally visible. Assumed-size and zero-sized base-address behavior must match the standard. Pointer deallocation validates runtime pointer payloads before freeing.

## Test/Build Signals

Build signals are exported CFI symbols. Tests should cover allocation/deallocation errors, section strides including zero stride, contiguity, select-part bounds, pointer lower-bound overrides, invalid descriptors, and type-code alias equality.
