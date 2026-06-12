# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Exceptions.cpp

## Purpose

This file emits runtime and low-level calls for IEEE/floating-point exception support. It maps Fortran exception masks and status operations to runtime functions and C floating-point environment routines.

## Important APIs/data structures

The exported helpers are `genMapExcept`, `genFeclearexcept`, `genFeraiseexcept`, `genFetestexcept`, `genFedisableexcept`, `genFeenableexcept`, `genFegetexcept`, `genSupportHalting`, `genGetUnderflowMode`, `genSetUnderflowMode`, `genGetModesTypeSize`, and `genGetStatusTypeSize`.

## Control flow

All helpers are direct call builders. They fetch the runtime function by key, pass zero or one operand as required, and return the first result for query functions. Void operations emit only the call.

## Dependencies

The file depends on `Runtime/Exceptions.h`, `FIRBuilder.h`, `RTBuilder.h`, and `flang/Runtime/exceptions.h`. Runtime keys include both named runtime routines and C-style `fe*` names.

## Integration points

IEEE intrinsic and exception-status lowering uses these helpers to map Fortran exception sets, control halting support, test or raise exceptions, and query underflow/status storage sizes. The low-level declarations created elsewhere must agree with these runtime keys.

## Risks

Target support for enabling/disabling floating-point traps can vary. Signature mismatch for C `fe*` functions or runtime exception helpers would produce invalid calls. The file does not perform mask validation; callers must provide compatible exception operands.

## Test/build signals

Tests should cover IEEE exception mapping, clear/raise/test flows, trap enable/disable where supported, underflow mode get/set, and mode/status type size queries. Build signals include successful runtime key lookup and generated call verification.
