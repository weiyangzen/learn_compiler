# Research: sources/linux/drivers/pcmcia/cs_internal.h

## Purpose
This header defines internal contracts shared by the PCMCIA core modules. It is not intended for socket or client drivers; it binds together socket lifecycle, resource management, CIS access, CardBus handling, and the 16-bit PCMCIA bus callback interface.

## Important APIs/data structures
- `config_t` stores per-function configuration state, reference count, and I/O and memory resource arrays.
- `struct cis_cache_entry` stores cached CIS reads by address, length, and attribute/common-space selector.
- `struct pccard_resource_ops` defines socket resource backends: memory validation, I/O allocation, memory allocation, init, and exit.
- Socket and config state flags include `CONFIG_LOCKED`, `CONFIG_IRQ_REQ`, `CONFIG_IO_REQ`, `SOCKET_PRESENT`, `SOCKET_INUSE`, `SOCKET_SUSPEND`, `SOCKET_CARDBUS`, and window request bits.
- `struct pcmcia_callback` is the registration interface from the `pcmcia` bus layer back into `pcmcia_core`.

## Control flow
The header is declarative, but it documents the core flow boundaries: socket drivers register sockets with `cs.c`; `ds.c` registers a `pcmcia_callback`; `cs.c` calls callback methods on add/remove/suspend/resume/requery; resource and CIS helpers operate through the declared shared state and socket locks.

## Dependencies
It depends on `linux/kref.h` plus types provided by included PCMCIA headers in users of this file, such as `struct pcmcia_socket`, `tuple_t`, and `cisdata_t`.

## Integration points
`cs.c`, `ds.c`, `cistpl.c`, `pcmcia_cis.c`, `pcmcia_resource.c`, and CardBus/resource-manager files include this header. It exposes `pcmcia_socket_class`, `pcmcia_socket_list`, CIS helper prototypes, resource helper prototypes, CardBus helpers, and socket event constants.

## Risks
Because this header is the internal ABI between separately built objects, changing structures or prototypes can break module boundaries. Locking expectations are partly encoded in comments and callers, especially for `ops_mutex` around CIS/resource operations. It explicitly warns that socket/client drivers must not include it, preventing leakage of unstable internals.

## Test/build signals
Build signals include successful compilation of `pcmcia_core`, `pcmcia`, and `pcmcia_rsrc` objects without unresolved symbols. Runtime signals are indirect: callback registration succeeds, CIS parsing works, resources allocate/release, and CardBus helpers are visible when configured.
