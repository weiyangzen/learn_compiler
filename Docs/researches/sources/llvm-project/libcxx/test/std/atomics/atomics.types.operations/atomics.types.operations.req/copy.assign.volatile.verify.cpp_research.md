# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.req/copy.assign.volatile.verify.cpp

## Purpose
This negative test verifies that volatile copy assignment for `std::atomic<int>` is deleted.

## Important APIs/Data Structures
It uses `std::atomic<int>` and the deleted volatile copy-assignment operator declared by the atomic requirements.

## Control Flow
Function `f()` declares `volatile std::atomic<int> obj1` and `std::atomic<int> obj2`, then attempts `obj1 = obj2`. The test expects overload resolution to select a deleted assignment operator.

## Dependencies
Only `<atomic>` is included. The expected diagnostic is interpreted by libc++'s verify test infrastructure.

## Integration Points
This file validates scalar atomic copy-assignment restrictions, complementing the pointer version in the same directory.

## Risks
The main conformance risk is accidental copy assignability for atomic objects. The annotation is also sensitive to compiler diagnostic wording.

## Test/Build Signals
Passing means the compiler emits the expected error; no executable is produced.
