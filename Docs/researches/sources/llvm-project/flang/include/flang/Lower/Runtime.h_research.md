# Research: sources/llvm-project/flang/include/flang/Lower/Runtime.h

## Purpose
`Runtime.h` declares lowering entry points for non-I/O, non-math Fortran runtime-related statements and pointer association operations.

## Important APIs/Data Structures
- Statement lowering functions cover notify wait, event post/wait, lock/unlock, fail image, stop, and pause.
- Pointer helpers include `genPointerAssociate`, `genPointerAssociateRemapping`, and `genPointerAssociateLowerBounds`.

## Control Flow
The header contains declarations only. Implementations lower parser statements into runtime calls and descriptor/address updates. Pointer helper variants handle direct association, remapping with bounds and monomorphic status, and lower-bound-only association.

## Dependencies
It uses parser statement forward declarations, MLIR location/value, FIR builder/character box forward declarations, and `AbstractConverter`.

## Integration Points
The lowering bridge dispatches runtime-related action statements here. Pointer assignment and pointer descriptor update code call the pointer association helpers.

## Risks
Pointer association must preserve bounds, remapping semantics, type information, and pointer descriptor consistency. Runtime statement lowering must respect STAT/ERRMSG and image/team semantics where relevant.

## Test/Build Signals
Tests should cover STOP/PAUSE, lock/event/notify statements, FAIL IMAGE, and pointer assignment/remapping/lower-bound behavior. Build coverage catches runtime interface or parser declaration drift.
