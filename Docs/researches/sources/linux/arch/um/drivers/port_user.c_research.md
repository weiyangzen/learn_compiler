# Research: sources/linux/arch/um/drivers/port_user.c

## Purpose
Host-side frontend for `port:` channels. It parses the port number, requests kernel-side listener state, opens a waiting connection, and launches the external `port-helper` program for telnet mediation.

## Important APIs/data structures
Defines `struct port_chan`, exports `port_ops`, and implements `port_listen_fd` plus `port_connection` for use by `port_kern.c`.

## Control flow
Channel init parses `port:<n>`, asks `port_data(n)` for shared listener state, and later `port_open` blocks in `port_wait` until a connection is available. Incoming TCP accepts in `port_connection` are wrapped with a helper process that inherits the socket on stdio and returns a secondary control socket over fd 3.

## Dependencies
Depends on `port.h`, `chan_user.h`, `os.h`, and the external `uml-utilities` port-helper binary, overridable through `UML_PORT_HELPER`.

## Integration points
Supplies both the backend vtable consumed by `chan_kern.c` and the helper functions consumed by `port_kern.c`.

## Risks
The backend depends on an external helper executable and on host networking. Missing helper binaries or mismatched helper protocol will make the channel unusable at runtime even though the kernel side built correctly.

## Test/build signals
Signals are successful listener startup, correct announce strings, and working interactive sessions over the configured TCP port.
