# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Intrinsics.h

## Purpose
`Runtime/Intrinsics.h` declares miscellaneous Fortran runtime-call builders for intrinsics that do not belong to narrower runtime headers. It covers pointer association, timing/date, flushing and file position helpers, memory allocation/free, random number support, rename, system clock, signal/sleep, `TRANSFER`, and descriptor diagnostics.

## Important APIs/Data Structures
Important APIs include `genAssociated`, `genPointerAssociate`, `genPointerAssociateRemapping`, `genCpuTime`, `genDateAndTime`, `genDsecnds`, `genEtime`, `genFlush`, `genFree`, `genFseek`, `genFtell`, `genGetUID`, `genGetGID`, `genMalloc`, `genRandomInit`, `genRandomNumber`, `genRandomSeed`, `genRename`, `genSecnds`, `genTime`, `genTimef`, `genTransfer`, `genTransferSize`, `genSystemClock`, `genSignal`, `genSleep`, `genChdir`, `genIrand`, `genRand`, and `genShowDescriptor`. It uses `fir::CharBoxValue` for date/time character outputs.

## Control Flow
Intrinsic lowering prepares scalar values, boxes, and optional placeholders, then emits the matching runtime call. Some helpers return scalar values such as timings, IDs, allocation pointers, or statuses; others update descriptors or output boxes by side effect.

## Dependencies
The header uses `<optional>` and forward declarations for MLIR location/type/value, `fir::CharBoxValue`, and `fir::FirOpBuilder`. It depends on runtime API contracts and FIR descriptors.

## Integration Points
This header backs many `IntrinsicCall.h` generator methods and overlaps semantically with pointer, command, reduction, and numeric runtime headers. It is the general-purpose runtime interface for lower-frequency or legacy intrinsic calls.

## Risks
The collection is heterogeneous, so each function has distinct ABI and optional-argument rules. Pointer association/remapping must preserve descriptor bounds and monomorphic/polymorphic state. `TRANSFER` and random routines are descriptor-sensitive; system calls are platform-sensitive.

## Test/Build Signals
Tests should cover random intrinsics, time/date intrinsics, pointer association, `TRANSFER` with and without size, file position calls, system clock optional arguments, and GNU extensions. Runtime behavior should be checked where platform variability permits.
