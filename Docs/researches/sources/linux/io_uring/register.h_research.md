# Research: sources/linux/io_uring/register.h

## Purpose
Declares the small cross-file registration helpers needed outside `register.c`.

## Important APIs/Data Structures
Exports `io_eventfd_unregister(struct io_ring_ctx *ctx)` and `io_unregister_personality(struct io_ring_ctx *ctx, unsigned id)`. Both operate on ring context registration state.

## Control Flow
The header has no implementation. It allows other teardown or resource code to invoke eventfd/personality unregister paths consistently with the register syscall implementation.

## Dependencies
Relies on `struct io_ring_ctx` declarations from the broader io_uring type graph. It uses an include guard `IORING_REGISTER_H`.

## Integration Points
`rsrc.c` includes this header, and central io_uring teardown paths can use the declarations to remove registered eventfd or personality state.

## Risks
The surface is intentionally narrow; adding broad registration dispatch declarations here would increase coupling. Signature mismatch would surface as compile/link failures across teardown code.

## Test/Build Signals
Successful kernel build confirms declarations match implementations. Runtime signals are clean unregister behavior for eventfd and personalities during explicit unregister and ring destruction.
