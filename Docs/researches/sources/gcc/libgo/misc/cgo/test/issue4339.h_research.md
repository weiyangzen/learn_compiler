# Research: sources/gcc/libgo/misc/cgo/test/issue4339.h

## Purpose
This header defines the struct and function-pointer contract for a cgo regression involving C function pointers stored inside structs.

## Important APIs/Data Structures
The key data structure is `struct Issue4339` with fields `name` and `bar`, plus declarations for `exported4339` and `handle4339`.

## Control Flow
There is no executable control flow here. The header’s main job is making the struct and callback signatures visible to both C and Go-facing compilation units.

## Dependencies
It depends on the companion implementation `issue4339.c` and on consumers including the header before referencing the exported variable or handler.

## Integration Points
It forms the ABI boundary for the issue 4339 cgo test, where Go code inspects or passes around C structs holding function pointers.

## Risks
Function-pointer fields are especially sensitive to mismatched declarations and calling conventions. Any header drift from the implementation would invalidate the test immediately.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
