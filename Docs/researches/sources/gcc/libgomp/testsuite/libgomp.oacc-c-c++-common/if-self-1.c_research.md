# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/if-self-1.c

## Purpose
This run test checks how `if` and `self` interact on a `serial` construct.

## Important APIs/Data Structures
Local functions: `test`, `main`. Key OpenACC directives here are `#pragma acc serial copyout(ret) if(i) self(s)`. Runtime/library entry points referenced directly include `acc_on_device`, `acc_device_host`. The `ACC_MEM_SHARED` macro gates several assertions, so host-shared and discrete-device behavior are both part of the contract. Direct includes in this file are `#include <openacc.h>`.

## Control Flow
Helper `test` launches `#pragma acc serial copyout(ret) if(i) self(s)` and stores whether execution observed the host device. `main` then covers four `(if, self)` combinations and varies expectations with `ACC_MEM_SHARED`.

## Dependencies
Compile-time dependencies are the listed headers `<openacc.h>`. Dejagnu metadata in the header uses `dg-bogus`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
Its integration point is the standard libgomp OpenACC compile-and-run pipeline: front end parsing, offload lowering, runtime launch, and result copy-back.

## Risks
The risk is clause precedence confusion: `self` is supposed to force host execution, while `if` can suppress offload. The combination must not accidentally pick the device when the host is required.

## Test/Build Signals
Runtime success is all four calls returning the expected host/device indicator. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
