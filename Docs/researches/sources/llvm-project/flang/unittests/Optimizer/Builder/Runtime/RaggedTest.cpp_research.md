# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/Runtime/RaggedTest.cpp

## Purpose
This GoogleTest validates runtime-call generation for ragged array allocation and deallocation support.

## Important APIs/Data Structures
- `fir::runtime::genRaggedArrayAllocate()` emits `_FortranARaggedArrayAllocate`.
- `fir::runtime::genRaggedArrayDeallocate()` emits `_FortranARaggedArrayDeallocate`.
- `RuntimeCallTest` supplies dummy header values and integer constants.
- `checkCallOpFromResultBox()` verifies call use chains from generated or passed values.

## Control Flow
The allocation test builds dummy element-size and extent values plus a header, calls the allocation generator, and checks the expected runtime call. The deallocation test passes a dummy header to the deallocation generator and verifies the emitted call.

## Dependencies
The file includes `Runtime/Ragged.h`, `RuntimeCallTestBase.h`, and GoogleTest.

## Integration Points
Ragged array support is a specialized lowering/runtime interface. This test protects the compiler-side call contract for allocating and releasing ragged array descriptors or headers.

## Risks
The header is explicitly a dummy value, so the test does not validate layout or runtime semantics. ABI changes in ragged-array support require updating expected symbol names or arities.

## Test/Build Signals
Built into `FlangOptimizerTests`. Passing confirms the ragged runtime builder emits the expected allocation/deallocation calls.
