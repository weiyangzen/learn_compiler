# Research: sources/linux/drivers/pcmcia/rsrc_mgr.c

## Purpose
Provides generic PCMCIA resource-management helpers and the static-map resource operations used by socket controllers with fixed IO/memory mappings.

## Important APIs/data structures
Exports `pcmcia_make_resource()` and `pccard_static_ops`. `static_init()` marks socket resource setup complete. `static_find_io()` derives an IO base from `s->io_offset` and the requested low address bits.

## Control flow
Static sockets do not maintain a resource database. During resource initialization, `static_init()` sets `resource_setup_done`. When the core requests an IO range, `static_find_io()` verifies that the socket has an IO offset, combines it with the requested low 12 bits, and returns no parent resource.

## Dependencies
Uses Linux resource allocation structures, slab allocation, PCMCIA socket-service definitions, and internal Card Services declarations from `cs_internal.h`.

## Integration points
SoC/static-map socket drivers such as `soc_common.c` and `xxs1500_ss.c` assign `socket.resource_ops = &pccard_static_ops`. Nonstatic resource code also uses `pcmcia_make_resource()` to allocate resource descriptors.

## Risks
`pcmcia_make_resource(start, end, ...)` treats the second argument as a size-like length and stores `start + end - 1`; callers must pass a length, not an inclusive end. Static IO mapping fails if `io_offset` is missing.

## Test/build signals
Exports are consumed by socket drivers at build/link time. Runtime signals are `available_resources_setup_done` becoming true immediately for static sockets and successful IO window mapping through the socket's `io_offset`.
