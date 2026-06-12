# Research: sources/llvm-project/flang/include/flang/Lower/ConvertVariable.h

## Purpose
This header declares FIR/MLIR lowering helpers for variable instantiation, symbol mapping, globals, common blocks, default initialization, runtime type info globals, attributes, declaration ops, and array packing.

## Important APIs/Data Structures
`AggregateStoreMap` maps scope/offset keys to aggregate storage values for equivalence/common alias handling. APIs include `instantiateVariable`, `hasDefaultInitialization`, `defaultInitializeAtRuntime`, `initializeCloneAtRuntime`, `defineModuleVariable`, `defineCommonBlocks`, `genCommonBlockMember`, `mapSymbolAttributes`, `mapCallInterfaceSymbolsForResult`, `mapCallInterfaceSymbolsForDummyArgument`, `genInitialDataTarget`, `defineGlobal`, `genExtAddrInInitializer`, `createIntrinsicModuleGlobal`, `createRuntimeTypeInfoGlobal`, `translateSymbolAttributes`, `genDeclareSymbol`, `getCrayPointeeBoxType`, `genPackArray`, and `genUnpackArray`.

## Control Flow
Scope lowering instantiates variables into a symbol map, using aggregate store tracking for equivalences. Module/common variables are defined as globals before scopes need them. Call interface mapping instantiates symbols required by result or dummy specification expressions. HLFIR declaration generation maps `hlfir.declare` results to semantic symbols.

## Dependencies
The header depends on lowering support utilities, symbol map, FIR builder and attributes, semantic symbols/scopes, MLIR values, LLVM dense maps, CUF attributes, caller interface, statement contexts, and PFT variables.

## Integration Points
Function/module/program lowering calls these helpers when entering scopes and defining globals. Call lowering uses symbol mapping helpers for specification expressions. Initializer lowering and runtime type info generation use the global/initial-data APIs.

## Risks
Variable lowering has high aliasing and initialization risk: equivalence storage, common block offsets, default initialization/finalization, HLFIR declaration mapping, global initializer restrictions, CUDA attributes, Cray pointers, and packed array cleanup must stay consistent. Some APIs are marked low-level and should only be used when `instantiateVariable` is unsuitable.

## Test/Build Signals
Tests should cover local/module variables, common blocks, equivalence, default initialization, clone initialization, globals with initial targets, intrinsic module globals, runtime type info globals, call specification symbols, HLFIR declarations, Cray pointees, and pack/unpack of noncontiguous arrays.
