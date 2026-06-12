# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/deviceptr-1.c

## Purpose
This run test verifies `deviceptr` handling for raw pointer values inside both `kernels` and `parallel` constructs.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc data copyout (a_1, a_2)`, `#pragma acc kernels deviceptr (a)`, `#pragma acc data deviceptr (a)`, `#pragma acc parallel copyout (a_1, a_2)`. The `ACC_MEM_SHARED` macro gates several assertions, so host-shared and discrete-device behavior are both part of the contract. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
The file binds `a` to a fake device address constant, enters one `kernels deviceptr(a)` case and one `data deviceptr(a)` plus `parallel` case, and captures both the pointer value itself and the address of the pointer variable.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`.

## Integration Points
The file deliberately compares or mixes `kernels` and `parallel` execution paths, so it integrates multiple OpenACC lowering pipelines in one test.

## Risks
The subtle risk is confusing the device pointer value with the host address of the local pointer variable. On discrete targets the pointed-to value should be preserved but `&a` inside the region should not alias the host stack slot.

## Test/Build Signals
Runtime success requires `a_1` to equal the original pointer value and `a_2` to match or differ from `&a` according to `ACC_MEM_SHARED`. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
