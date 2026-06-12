# Research: sources/llvm-project/flang/unittests/Optimizer/InternalNamesTest.cpp

## Purpose
This unit test validates FIR `NameUniquer` spelling rules for Fortran internal names, including common blocks, generated symbols, constants, procedures, variables, types, namelists, dispatch tables, and type descriptors.

## Important APIs/Data Structures
The local `DeconstructedName` helper mirrors `NameUniquer::DeconstructedName`, and `validateDeconstructedName()` compares parsed components. The tests exercise `doCommonBlock()`, `doGenerated()`, `doConstant()`, `doProcedure()`, `doType()`, `doIntrinsicTypeDescriptor()`, `doDispatchTable()`, `doVariable()`, `doProgramEntry()`, `doNamelistGroup()`, `deconstruct()`, `needExternalNameMangling()`, `isModuleScopeDataUniquedName()`, `isExternalFacingUniquedName()`, `getTypeDescriptorName()`, and `getTypeDescriptorBindingTableName()`.

## Control Flow
Each gtest case builds one or more mangled names, compares exact expected strings, or deconstructs a spelling and checks the decoded kind, module path, procedure path, block id, base name, and kind parameters. Later tests feed deconstructed names into external-facing predicates and descriptor-name helpers.

## Dependencies
It depends on `flang/Optimizer/Support/InternalNames.h`, gtest, LLVM string/vector support, and standard optional/string headers.

## Integration Points
The file is a regression surface for FIR lowering, runtime symbol lookup, descriptor emission, and external name mangling decisions that all rely on stable uniqued-name encodings.

## Risks
Because the tests assert literal mangled spellings, intentional encoding changes require coordinated updates. Edge cases around blank procedure components, negative kind values, case folding, externally visible names, and module-scope data are specifically covered because mistakes would affect linkage or descriptor lookup.

## Test/Build Signals
The build signal is inclusion in the Flang optimizer unit tests. Runtime signal is a passing gtest binary with no mismatches in exact mangled strings or deconstructed fields.
