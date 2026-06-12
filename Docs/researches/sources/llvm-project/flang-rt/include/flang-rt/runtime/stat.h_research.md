# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/stat.h

## Purpose

`stat.h` centralizes runtime `STAT=` values and helper APIs for returning or reporting status from executable Fortran statements.

## Important APIs/Data Structures

`enum Stat` maps `StatOk`, CFI interoperability errors, standard Fortran status values, processor-defined runtime values, and `StatContinue`. `StatErrorString()`, `ToErrmsg()`, and `ReturnError()` are the exported helpers.

## Control Flow

Runtime APIs compute a status, optionally copy a message into an `ERRMSG=` descriptor, and either return the status when `STAT=` is present or terminate through a `Terminator` when no `STAT=` was provided.

## Dependencies

The header depends on CFI status constants, runtime magic-number constants, API attributes, `Descriptor`, and `Terminator` declarations.

## Integration Points

Allocation, pointer, CUDA, work-queue, and many intrinsic APIs use these values as their common status vocabulary.

## Risks

Values must stay synchronized with public magic numbers and ISO CFI constants. `StatContinue` is internal work-queue control flow and must not collide with user-visible statuses.

## Test/Build Signals

Build signals are consistent inclusion across runtime code. Tests should verify `STAT=`/`ERRMSG=` behavior, standard numeric values, CFI error propagation, and no accidental termination when `hasStat` is true.
