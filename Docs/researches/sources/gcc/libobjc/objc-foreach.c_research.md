# Research: sources/gcc/libobjc/objc-foreach.c

## Purpose
`objc-foreach.c` implements the runtime hook used by Objective-C fast enumeration when a collection mutates during iteration. It provides the default failure policy and a customization hook for higher-level libraries.

## Important APIs/Data Structures
The exported APIs are `objc_setEnumerationMutationHandler` and `objc_enumerationMutation`. Internal state is a single function pointer, `__objc_enumeration_mutation_handler`, storing an optional client-supplied callback.

## Control Flow
Callers may install a mutation handler once by storing a function pointer. When `objc_enumerationMutation` is invoked, it first calls that handler if present and then unconditionally aborts through `_objc_abort`, because continued iteration after mutation is considered unsafe.

## Dependencies
The implementation depends on `objc-private/error.h` for the fatal abort path and on `objc/runtime.h` for the public declarations. It uses only basic Objective-C `id` types otherwise.

## Integration Points
Compiler-generated fast-enumeration support or collection classes can invoke `objc_enumerationMutation` when mutation is detected. Foundation-like layers can install their own reporting hook via `objc_setEnumerationMutationHandler`, but they cannot suppress the final abort implemented here.

## Risks
The fixed abort-after-callback policy means clients can log or annotate the failure but cannot recover in-process. Any code expecting Apple-style exception-based mutation handling would need an external layer to translate behavior before reaching this default implementation.

## Test/Build Signals
Build verification is linkage of the two symbols. Runtime verification is that mutation detection reliably terminates iteration, optionally runs the installed hook first, and emits the expected diagnostic rather than allowing silent iterator corruption.
