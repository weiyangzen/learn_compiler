# Research: sources/gcc/libgo/misc/cgo/test/issue4029.c

## Purpose
This file wraps `dlopen`, `dlsym`, and `dlclose` so cgo can treat opaque dynamic-loader handles as integer-like `uintptr_t` values instead of Go pointers.

## Important APIs/Data Structures
The important APIs are `dlopen4029`, `dlsym4029`, `dlclose4029`, and `call4029`. They bridge between C loader handles and Go-safe numeric representations to avoid confusing the garbage collector.

## Control Flow
The wrappers are trivial one-call adapters; `call4029` simply casts a `void*` back to a function pointer and invokes it. The only conditional logic is expressed through build tags that exclude unsupported target combinations.

## Dependencies
It depends on `<dlfcn.h>` and a platform where the dynamic loader APIs exist. The file is excluded on Windows and some static/internal-PIE combinations precisely because the assumptions do not hold there.

## Integration Points
It integrates with cgo dynamic-loading regression tests and with Go code that needs to pass loader handles across the language boundary without pretending they are Go heap pointers.

## Risks
Casting function pointers and loader handles through integers is always ABI-sensitive. The safety claim also rests on Go code never treating these `uintptr_t` values as ordinary pointers.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
