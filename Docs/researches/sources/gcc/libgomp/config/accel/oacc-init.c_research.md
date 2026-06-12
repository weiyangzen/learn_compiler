# Research: sources/gcc/libgomp/config/accel/oacc-init.c

## Purpose
This file supplies the fallback runtime implementation of `acc_on_device` for accelerator OpenACC builds when the compiler cannot inline the builtin directly.

## Important APIs/Data Structures
The sole API is `acc_on_device(acc_device_t dev)`, compiled with an explicit `__optimize__("O2")` attribute.

## Control Flow
The function simply forwards to `__builtin_acc_on_device(dev)`. The important detail is not algorithmic complexity but forcing the compiler to expand the builtin instead of recursively calling the runtime wrapper.

## Dependencies
It depends on `openacc.h` and compiler support for `__builtin_acc_on_device`.

## Integration Points
This sits at the boundary between frontend-generated OpenACC calls and the accelerator runtime. It exists specifically for cases where users disable the builtin or call through a function pointer.

## Risks
Without the optimization attribute, the wrapper could recurse infinitely if the compiler lowered the builtin back to the library call. The function therefore encodes a subtle compiler-runtime contract.

## Test/Build Signals
Signals include successful expansion of `acc_on_device` under optimized builds and correct behavior when the builtin is not inlined at the call site.
