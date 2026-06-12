# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Intrinsics.cpp

## Purpose

This file emits runtime calls for miscellaneous Fortran intrinsics and extensions that do not belong to a narrower runtime builder file. It covers pointer association, time/date routines, allocation/free wrappers, random number/seed handling, file-position extensions, transfer, system clock, signal/sleep/chdir, random extension functions, and descriptor debugging.

## Important APIs/data structures

The public APIs include `genAssociated`, `genCpuTime`, `genDateAndTime`, `genDsecnds`, `genEtime`, `genFlush`, `genFree`, `genFseek`, `genFtell`, `genGetGID`, `genGetUID`, `genMalloc`, `genRandomInit`, `genRandomNumber`, `genRandomSeed`, `genRename`, `genSecnds`, `genTime`, `genTimef`, `genTransfer`, `genTransferSize`, `genSystemClock`, `genSignal`, `genSleep`, `genChdir`, `genIrand`, `genRand`, and `genShowDescriptor`.

The file defines `ForcedRandomNumberReal16` as a custom runtime type model for `RandomNumber16`, because the normal runtime key machinery needs a specific real*16 descriptor signature.

## Control flow

Most helpers fetch a runtime function, adapt arguments with `createArguments`, add source filename/line operands where needed, and emit a call. `genDateAndTime` splits optional character boxes into buffer/length pairs and substitutes zero values for absent date/time/zone arguments. `genRandomNumber` inspects the descriptor element type and selects a real*16-specific runtime when needed.

`genRandomSeed` contains the main dispatch logic: no present arguments calls the default seeding routine; multiple present arguments call the generic `RandomSeed`; exactly one present argument selects `RandomSeedSize`, `RandomSeedPut`, or `RandomSeedGet`. `genSystemClock` emits per-argument conditional stores, guarding pointer/allocatable and dynamically optional arguments before calling count/rate/max runtime functions. `genSignal` converts integer handlers into function-pointer values or extracts a boxed procedure address, calls the runtime, and conditionally stores status.

## Dependencies

The file depends on box and FIR builder utilities, runtime builder support, FIR op support, parser and semantics headers, runtime extension/misc/random/time/stop/pointer headers, LLVM debug support, `<optional>`, and `<signal.h>`.

## Integration points

This is a broad integration layer for intrinsic lowering. It receives already-lowered FIR values from `IntrinsicCall` logic and emits runtime calls or small control-flow regions. It also bridges optional argument lowering, character boxes, descriptor-based transfer, pointer association, and C/POSIX-like extension behavior.

## Risks

Optional argument handling is subtle in `genDateAndTime`, `genRandomSeed`, `genSystemClock`, and `genSignal`. Real*16 random-number support depends on the custom type model matching the runtime. `genSystemClock` must store results only when optional, pointer, or allocatable arguments are present. `genSignal` has ABI risk around integer-to-function-pointer conversion and boxed procedure handling.

## Test/build signals

Tests should cover random seed argument combinations, real*16 random number calls, optional date/time/zone arguments, system clock with optional and pointer/allocatable results, signal handler forms, transfer with and without size, malloc/free wrappers, and time/file-position extensions. MLIR verifier tests should check generated conditional regions and call signatures.
