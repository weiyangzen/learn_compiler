# Research: sources/llvm-project/flang/lib/Lower/HostAssociations.cpp

## Purpose

`HostAssociations.cpp` implements lowering support for Fortran host association in internal procedures. It builds a host tuple containing captured local variables, passes a reference to that tuple into internal procedures, and reconstructs symbol-map bindings inside the internal procedure. Global or threadprivate host variables are handled separately by instantiating their global storage rather than placing them in the tuple.

The file defines a category-based capture mechanism so type selection, host-side tuple population, and internal-procedure tuple extraction use the same classification for each symbol.

## Important APIs and Data Structures

- `Fortran::lower::HostAssociations::addSymbolsToBind(...)`: partitions captured symbols into tuple captures and global captures.
- `Fortran::lower::HostAssociations::hostProcedureBindings(...)`: allocates the host tuple and stores captured values into it in the host procedure.
- `Fortran::lower::HostAssociations::internalProcedureBindings(...)`: instantiates global captures, finds the tuple argument, loads tuple elements, and binds host-associated symbols in the internal procedure.
- `Fortran::lower::HostAssociations::getArgumentType(...)`: computes the `!fir.ref<tuple<...>>` argument type for tuple captures.
- `walkCaptureCategories(...)`: central dispatcher selecting a `Captured*` class for each symbol.
- Capture classes: `CapturedSimpleScalars`, `CapturedProcedure`, `CapturedCharacterScalars`, `CapturedPolymorphicScalar`, `CapturedAllocatableAndPointer`, and `CapturedArrays`.
- Visitor structs: `GetTypeInTuple`, `InstantiateHostTuple`, and `GetFromTuple`.

Important values include `tupleSymbols`, `globalSymbols`, the cached `argType`, `fir::ExtendedValue` host values, tuple element addresses from `fir::CoordinateOp`, and `SymMap` bindings created through `genDeclareSymbol`.

## Control Flow

`addSymbolsToBind` records the host scope and partitions requested captures. Symbols that are global or OpenMP threadprivate are stored by ultimate symbol in `globalSymbols`; the rest are stored in tuple order in `tupleSymbols`.

For the host procedure, `hostProcedureBindings` exits if there are no tuple captures. Otherwise it obtains the tuple argument type, allocates tuple storage, computes each tuple element address, fetches the current host symbol `ExtendedValue`, and calls `walkCaptureCategories` with an `InstantiateHostTuple` visitor. Each capture class stores the right representation into the tuple. Finally the converter records the tuple address.

For the internal procedure, `internalProcedureBindings` first instantiates global captures by walking host-scope variables and calling `instantiateVariable`; threadprivate symbols additionally get `genThreadprivateOp`. For tuple captures, it finds the function argument matching the computed tuple type, binds that tuple in the converter, loads each tuple element, and calls `walkCaptureCategories` with a `GetFromTuple` visitor to rebuild the internal symbol binding.

`getArgumentType` builds and caches a reference to an MLIR tuple. Each tuple element type comes from the same category dispatch used by host-side storage and internal-side extraction.

## Dependencies

This file depends on semantic classification helpers, `BoxAnalyzer`, type conversion, variable conversion, call-interface types, OpenMP lowering for threadprivate handling, FIR builder operations, character helpers, mutable box helpers, fatal error support, and MLIR tuple/reference types.

It also relies on `ConvertVariable.cpp` entry points such as `genDeclareSymbol`, `instantiateVariable`, and `getCrayPointeeBoxType` to keep host-associated symbols consistent with normal variable lowering.

## Integration Points

- Function interface lowering uses `getArgumentType` to add the hidden host-association tuple argument.
- Host procedure lowering uses `hostProcedureBindings` before calls to internal procedures so the tuple exists and is populated.
- Internal procedure lowering uses `internalProcedureBindings` to make captured host symbols available through the local `SymMap`.
- Call lowering can propagate the tuple through nested internal procedure calls via the converter's bound host-association tuple.
- OpenMP integration appears through special treatment for `OmpThreadprivate` symbols.
- HLFIR integration happens through `bindCapturedSymbol`, which calls `genDeclareSymbol` with the `host_assoc` variable flag.

## Risks

- `walkCaptureCategories` must stay consistent across type creation, tuple population, and tuple extraction. Adding a new symbol category in only one phase would corrupt tuple ABI.
- Derived types with length parameters are mostly unsupported here and route to `TODO`.
- Optional boxed, polymorphic, and assumed-shape captures avoid unsafe descriptor reads by using presence checks or absent boxes; weakening those checks can produce invalid memory reads for absent optional arguments.
- Tuple element addressing uses special pointer typing because FIR references to references are forbidden; changes to FIR pointer rules may require updating `genTupleCoor`.
- Captured arrays may either be read into simpler values or kept boxed based on contiguity, polymorphism, derived length parameters, and assumed rank. Incorrect classification can lose lower bounds, dynamic type, or descriptor semantics.
- Global capture lookup walks host-scope variables to account for equivalenced globals; missing aggregate stores can break host association for storage-associated variables.

## Test and Build Signals

Useful tests should cover internal procedures capturing scalar variables, character scalars, dummy procedures, procedure pointers, allocatables, pointers, arrays with non-one lower bounds, optional assumed-shape arrays, polymorphic scalars, Cray pointees, globals, equivalenced globals, and OpenMP threadprivate variables. IR checks should verify the hidden tuple argument type, tuple allocation, `fir.coordinate_of`, tuple stores/loads, `hlfir.declare` with host association flags, absent-box handling for optional captures, and threadprivate ops for relevant globals.

Build signals include successful lowering and MLIR verification for nested internal procedures and no fatal "no host association argument found" errors when tuple captures are present.
