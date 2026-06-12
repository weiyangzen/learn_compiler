# Research: sources/linux/include/net/tcp_states.h

## Purpose
This header defines the canonical numeric values and bit masks for TCP socket states stored in `sk_state`. It is the shared state vocabulary used by TCP core, diagnostics, polling, shutdown, and state filters.

## Important APIs/Data Structures
- The first enum assigns `TCP_ESTABLISHED` through `TCP_BOUND_INACTIVE`, ending with `TCP_MAX_STATES`.
- `TCP_STATE_MASK` reserves four bits for normal state encoding.
- `TCP_ACTION_FIN` marks the state action associated with `TCP_CLOSE`.
- The second enum exposes `TCPF_*` bit masks for each state, suitable for state-set filtering.

## Control Flow
There is no executable control flow. Consumers compare a socket's state against the numeric `TCP_*` constants or build bitsets with `TCPF_*` masks. The pseudo-state `TCP_BOUND_INACTIVE` supports inet diagnostics rather than a wire-level TCP state.

## Dependencies
The file is standalone other than C preprocessor include guards. It depends on the convention that TCP state numbers remain stable for all users that store or expose these values.

## Integration Points
TCP implementation files use these values when transitioning connection lifecycle states. Netlink inet_diag, proc views, socket polling, shutdown logic, timers, and filtering APIs use the masks to select sets of sockets.

## Risks
The values are ABI-like inside the kernel and user-visible through diagnostics, so reordering can break filters and tools. `TCP_STATE_MASK` assumes state values fit within four bits; adding states beyond that range requires updating consumers. `TCP_MAX_STATES` must stay last.

## Test/Build Signals
Build signal is successful inclusion by TCP and inet diagnostic code. Runtime validation should cover state transitions, diagnostic filtering by `TCPF_*` masks, and pseudo-state reporting for bound inactive sockets.
