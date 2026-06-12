# Research: sources/gcc/libgo/misc/cgo/test/callback_c_gccgo.c

## Purpose
This `gccgo`-tagged variant tests the gccgo-specific C-to-Go panic bridge. It is the simpler counterpart to the gc-specific file and verifies that `_cgo_panic` directly terminates control flow when called from C.

## Important APIs/Data Structures
The key APIs are `callPanic`, `_cgo_panic`, and `_cgo_allocate`, all declared against the gccgo cgo runtime interface. There are no complex data structures beyond the panic string literal.

## Control Flow
The function simply calls `_cgo_panic("panic from C")` and expects never to return. That minimal flow isolates the gccgo panic entry path from the more elaborate `crosscall2` machinery used by the gc toolchain.

## Dependencies
It depends on gccgo-specific cgo exports and the `_cgo_export.h` declarations generated for the test build.

## Integration Points
This file is compiled only for the gccgo callback/panic test path. It lets the shared Go test logic validate both gc and gccgo behavior with toolchain-specific C shims.

## Risks
Like the gc variant, this is tightly coupled to runtime internals rather than public APIs. Any change in how gccgo exposes panic entry points would require keeping this fixture in lockstep.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
