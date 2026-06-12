# Research: sources/gcc/libgo/misc/cgo/test/callback_c_gc.c

## Purpose
This `gc`-tagged variant tests the gc toolchain’s SWIG-style panic trampoline from C into Go. It verifies that a C helper can invoke the internal `_cgo_panic` path via `crosscall2` and that control never returns normally.

## Important APIs/Data Structures
The central APIs are `callPanic`, `crosscall2`, `_cgo_panic`, and `_cgo_allocate`. The only data structure is a tiny struct carrying the panic string pointer to the Go-side panic helper.

## Control Flow
`callPanic` populates the argument struct, invokes `crosscall2(_cgo_panic, ...)`, and then intentionally writes through a nullish pointer if execution continues. That final write makes failure obvious: the test passes only if the Go panic path aborts normal C control flow.

## Dependencies
It depends on gc-specific cgo internals declared in `_cgo_export.h` and on runtime support for `crosscall2`. The build tag keeps it out of gccgo configurations that use a different panic bridge.

## Integration Points
This file is used by cgo callback tests that specifically model SWIG-generated wrappers. It sits on the boundary between generated C shims and the Go runtime panic machinery.

## Risks
The entire test assumes intimate knowledge of cgo runtime internals, so symbol or calling-convention drift can break it. The deliberate invalid memory write is also hazardous if the panic bridge unexpectedly returns or is optimized around incorrectly.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
