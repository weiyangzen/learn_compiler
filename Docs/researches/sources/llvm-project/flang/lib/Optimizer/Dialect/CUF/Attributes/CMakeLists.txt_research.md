# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/CUF/Attributes/CMakeLists.txt

## Purpose
This CMake file defines the `CUFAttrs` library, which packages CUDA Fortran dialect attributes separately from the full CUF dialect so both FIR and HLFIR can depend on the attributes.

## Important APIs/Data Structures
The key build declaration is `add_flang_library(CUFAttrs CUFAttr.cpp ...)`. It depends on generated CUF attribute and op includes and links LLVM support components plus MLIR LLVM IR export support.

## Control Flow
CMake creates the `CUFAttrs` target from `CUFAttr.cpp`, declares generated dependencies, and lists link components, MLIR dependencies, and MLIR libraries.

## Dependencies
The target depends on `CUFAttrsIncGen` and `CUFOpsIncGen`. It links `AsmParser`, `AsmPrinter`, and `Remarks`, depends on `MLIRIR`, and links `MLIRTargetLLVMIRExport`.

## Integration Points
`CUFAttrs` is linked by the main CUF dialect and by the FIR dialect library. This separation lets non-CUF dialect code inspect CUF data/procedure attributes without linking the full CUF operation implementation.

## Risks
The comment has trailing whitespace, but the functional risk is dependency drift: attribute definitions generated from TableGen must remain available before `CUFAttr.cpp` compiles. If attribute helpers begin using additional MLIR dialect libraries, this target must be updated.

## Test/Build Signals
Successful build of `CUFAttrs` validates generated include dependencies and link requirements. Tests for parsing/printing CUF attributes indirectly validate this target.
