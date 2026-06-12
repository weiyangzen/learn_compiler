# Research: sources/gcc/libgo/misc/cgo/test/issue8331.h

## Purpose
This header provides a tiny named struct type used to test cgo’s handling of typedef’d anonymous structs.

## Important APIs/Data Structures
The only data structure is `typedef struct { int i; } issue8331;`.

## Control Flow
There is no control flow. The file is pure type metadata intended to probe C parsing and generated Go bindings.

## Dependencies
It depends only on the C parser in the cgo test harness.

## Integration Points
It integrates with the issue 8331 regression covering how cgo names and exposes anonymous-struct typedefs.

## Risks
The whole test turns on preserving the typedef name and field shape exactly, so even trivial parser regressions matter.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
