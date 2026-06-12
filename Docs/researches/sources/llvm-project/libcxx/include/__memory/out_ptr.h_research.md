# Research: sources/llvm-project/libcxx/include/__memory/out_ptr.h

## Purpose
Implements C++23 `out_ptr_t` and `out_ptr` adapters for APIs that initialize a smart pointer through an output pointer parameter.

## Important APIs/Data Structures
`out_ptr_t<_Smart, _Pointer, _Args...>` stores a smart/raw pointer reference, optional construction/reset arguments, and a temporary pointer initialized to null. `out_ptr` is the factory.

## Control Flow
Construction resets or default-constructs the target smart pointer. Destruction does nothing if the temporary pointer is null; otherwise it calls `reset(ptr, args...)` when possible or reconstructs/assigns the smart pointer. Conversion operators expose `_Pointer*` or `void**`.

## Dependencies
Uses memory forward declarations, `addressof`, pointer traits helpers, smart-pointer detection traits, forwarding/move utilities, and `tuple`.

## Integration Points
Targets C APIs that allocate into `T**` while allowing callers to receive ownership in `unique_ptr`, compatible smart pointers, or raw pointers.

## Risks
`shared_ptr` without a deleter argument is rejected. Destructor-based transfer means constructor/reset compatibility and null handling are important.

## Test/Build Signals
Signals include unique pointer with deleter arguments, raw pointer assignment, null output behavior, `void**` conversion, unsupported `shared_ptr` diagnostics, and C++23 gating.
