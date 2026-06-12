# Research: sources/llvm-project/flang/include/flang/Optimizer/Support/InternalNames.h

## Purpose
`InternalNames.h` declares FIR's internal name mangling utilities for creating and deconstructing unique names for Fortran symbols and compiler-generated artifacts.

## Important APIs/data structures
Constants define separators and suffixes for mangled components, descriptors, binding tables, kind parameters, procedure pointers, and generated names. `fir::NameUniquer` defines `IntrinsicType`, `NameKind`, and `DeconstructedName`. APIs include `doCommonBlock`, `doConstant`, `doDispatchTable`, `doGenerated`, `doIntrinsicTypeDescriptor`, `doProcedure`, `doType`, `doTypeDescriptor`, `doVariable`, `doNamelistGroup`, `doProgramEntry`, `deconstruct`, external-facing checks, module ownership checks, descriptor/binding/component name helpers, `dropTypeConversionMarkers`, `replaceSpecialSymbols`, and `isSpecialSymbol`.

## Control flow
Callers construct names from module/procedure/block/name/kind inputs using `do*` helpers. Reverse mapping uses `deconstruct` to classify a name and recover scope-like components. Additional helpers transform names for ABI exposure, descriptor lookup, and target-toolchain-compatible generated symbols.

## Dependencies
The header depends on LLVM array/string references and standard integer/optional support.

## Integration points
Lowering, runtime type information, globals, external name conversion, compiler-generated name conversion, and module-scope data analysis rely on these mangling rules.

## Risks
The interface is documented as intentionally bijective; breaking that property can make deconstruction, descriptor lookup, and external mangling incorrect. Separator changes are ABI- and test-sensitive.

## Test/build signals
Tests should round-trip `do*` names through `deconstruct`, check module-scope/external-facing decisions, and verify descriptor, binding table, and special-symbol replacement names.
