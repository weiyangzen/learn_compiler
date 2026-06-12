# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/IR/CMakeLists.txt

## Purpose
This CMake file defines the `HLFIRDialect` library target containing the HLFIR dialect and operation implementations.

## Important APIs and Data Structures
- `add_flang_library(HLFIRDialect ...)` creates the target.
- Source files are `HLFIRDialect.cpp` and `HLFIROps.cpp`.
- Generated dependencies include `CUFAttrsIncGen`, `FIRDialect`, and `HLFIROpsIncGen`.
- Link libraries include `CUFAttrs` and `FIRDialect`.
- LLVM components include `AsmParser`, `AsmPrinter`, and `Remarks`.
- MLIR dependencies and libraries include `${dialect_libs}` and `MLIRIR`.

## Control Flow
CMake gathers global MLIR dialect libraries, declares the HLFIR dialect target, orders it after generated HLFIR op and CUF attribute generation, and links it against FIR, CUF, LLVM, and MLIR support libraries.

## Dependencies
The target depends on generated HLFIR operation/type/attribute files, FIR dialect types and ops, CUF attributes, MLIR IR, and all registered MLIR dialect libraries needed by generated operation definitions.

## Integration Points
Other optimizer libraries, including MIF and HLFIR transforms, link `HLFIRDialect` to parse, verify, build, and transform HLFIR operations and types.

## Risks
- New operations or interfaces in `HLFIROps.cpp` may require additional link libraries here.
- Broad `${dialect_libs}` use may hide undeclared direct dependencies.
- Generated dependency names must stay synchronized with TableGen outputs.

## Test/Build Signals
Primary signals are successful compilation of `HLFIRDialect.cpp` and `HLFIROps.cpp` and availability of generated includes. Lit tests that parse and verify HLFIR IR validate the target wiring.
