# Research: sources/llvm-project/flang/include/flang/Optimizer/CodeGen/DescriptorModel.h

## Purpose

`DescriptorModel.h` models C/C++ descriptor-related types as MLIR LLVM dialect types for CodeGen. It reflects `ISO_Fortran_binding.h` descriptor fields so FIR box lowering can build matching LLVM structures.

## Important APIs and Data Structures

The central abstraction is `TypeBuilderFunc`, a function pointer returning an `mlir::Type`. `getModel<T>()` specializations map C++ scalar and pointer types to MLIR integer or LLVM pointer types. `getDescFieldTypeModel<Field>()` reflects fields from `CFI_cdesc_t`; `getExtendedDescFieldTypeModel<Field>()` handles hard-coded extended descriptor fields.

## Control Flow

Template specializations are selected at compile time. For ISO descriptor fields, a dummy `CFI_cdesc_t` is structured-bound into eight fields, tied into a tuple, and the requested field type is mapped through `getModel`.

## Dependencies

Dependencies include the ISO Fortran binding wrapper, runtime descriptor constants, MLIR LLVM types, builtin types, LLVM unreachable support, and C++ tuple utilities.

## Integration Points

The file feeds FIR box and descriptor type conversion in CodeGen. It is conceptually linked with `TypeConverter.h`, descriptor constants, and runtime descriptor definitions.

## Risks

The comments explicitly call out the build-machine reflection assumption, which is risky for cross-compilation if build, host, and target layouts differ. Extended fields are hard-coded, so runtime descriptor layout changes require synchronized updates.

## Test/Build Signals

Build signals include compile-time validity of the reflected `CFI_cdesc_t` tuple and required `getModel` specializations. Test signals include descriptor layout checks, FIR box lowering tests, and cross-target tests sensitive to integer and pointer widths.
