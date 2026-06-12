# Research: sources/gcc/libgo/misc/cgo/test/issue4339.c

## Purpose
This fixture tests passing C structs that contain function pointers through cgo.

## Important APIs/Data Structures
The core items are the static function `impl`, the exported variable `exported4339`, and `handle4339(Issue4339 *x)`. The associated struct type comes from `issue4339.h` and contains a `char *name` plus a callback field `bar`.

## Control Flow
A statically initialized struct instance binds the string `"bar"` to the `impl` callback. `handle4339` receives a pointer to such a struct and invokes the embedded function pointer.

## Dependencies
It depends on the companion header and on callers preserving the struct layout exactly.

## Integration Points
This is used by the cgo regression for issue 4339, where Go code inspects or passes a C struct containing an embedded callback.

## Risks
Function pointers embedded in structs are a classic FFI sharp edge; any mismatch in declaration or calling convention leads to runtime crashes rather than type-safe failures.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
