# Research: sources/linux/arch/um/drivers/port.h

## Purpose
Shared declarations for the telnet-style port channel backend.

## Important APIs/data structures
Declares kernel/user cooperation points such as `port_data`, `port_wait`, `port_connection`, `port_listen_fd`, `port_remove_dev`, and `port_kern_free`.

## Control flow
User-side channel setup asks for kernel-side port state via `port_data`; later waits and helper-process connection handoff flow through the rest of the interface.

## Dependencies
Implemented jointly by `port_kern.c` and `port_user.c`.

## Integration points
This header is the contract between the generic channel backend wrapper and the accept/completion machinery behind it.

## Risks
Ownership of helper pids, sockets, and pending connections is split across files, so interface drift would be costly.

## Test/build signals
Signals are successful port listener setup and eventual delivery of connected FDs to waiting UML consoles.
