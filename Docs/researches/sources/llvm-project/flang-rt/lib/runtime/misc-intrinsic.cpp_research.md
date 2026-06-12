# Research: sources/llvm-project/flang-rt/lib/runtime/misc-intrinsic.cpp

## Purpose
`misc-intrinsic.cpp` implements miscellaneous runtime intrinsic helpers, notably file `RENAME` and `TRANSFER`/`TRANSFER` with explicit size.

## Important APIs/Data Structures
Public entry points are `RTDEF(Rename)`, `RTDEF(Transfer)`, and `RTDEF(TransferSize)`. The local `TransferImpl` establishes and allocates a result descriptor based on `MOLD`, copies raw bytes from `SOURCE`, and zero-fills any remaining result bytes.

## Control Flow
`Rename` trims trailing blanks from character descriptors, saves C strings, invokes host `rename`, and stores `errno` or zero in an optional status descriptor. `Transfer` computes the result extent when `MOLD` is an array, then calls `TransferImpl`; `TransferSize` passes the explicit element count through to `TransferImpl`.

## Dependencies
The file depends on descriptor support, terminator/tools helpers, optional support, and C headers for `rename`, `errno`, string, and algorithm utilities.

## Integration Points
Compiler lowering for intrinsic calls reaches these `RTDEF` symbols. `TransferImpl` integrates deeply with descriptor type/addendum handling and uses descriptor indexing to traverse source storage.

## Risks
`TRANSFER` must preserve raw storage semantics, so descriptor element lengths, addenda, zero-sized mold handling, and padding are sensitive. `RENAME` is host-only and crashes under device compilation.

## Test/Build Signals
Tests should cover scalar and array `TRANSFER`, explicit `SIZE=`, zero-sized source/mold edge cases, character and derived-type molds with addenda, successful and failing `RENAME`, optional status storage, and device-build exclusion for `RENAME`.
