# Research: sources/llvm-project/flang/unittests/Optimizer/FortranVariableTest.cpp

## Purpose
This GoogleTest file validates FIR debug/variable attribute construction for simple scalar, character scalar, simple array, and character array variables.

## Important APIs/Data Structures
- FIR operations and attributes from `flang/Optimizer/Dialect/FIROps.h` are under test.
- `fir::FortranVariableOpInterface`-related variable attributes are created on FIR allocation/variable operations.
- `fir::SequenceType`, character types, box/shape values, and name attributes represent variable metadata.
- The fixture initializes FIR dialects, an MLIR context, module, builder, and insertion point.

## Control Flow
Each test constructs a representative FIR variable value: simple scalar, character scalar with length, array with shape, or character array. It then creates or queries the associated Fortran variable metadata and verifies names, types, shape information, and character length handling.

## Dependencies
The file includes GoogleTest, FIROps, and InitFIR. It relies on FIR dialect registration and MLIR operation construction.

## Integration Points
Fortran variable metadata is consumed by lowering, debug info generation, and optimizer passes that need to understand source-level variable identity and shape. Character and array cases are important because they carry extra metadata beyond a base address.

## Risks
The test is sensitive to FIR operation and attribute schema changes. It checks representative cases but does not cover every variable category such as allocatable, pointer, polymorphic, or derived type components.

## Test/Build Signals
Included in `FlangOptimizerTests`. Passing indicates the covered variable metadata forms can be constructed and queried consistently.
