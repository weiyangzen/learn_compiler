# Research: sources/linux/include/linux/wait_api.h

## Purpose
This header is a compatibility or API-forwarding shim that includes `linux/wait.h`. It exists so users can include a wait API header name while receiving the full wait queue interface.

## Important APIs/data structures
- It does not define new structures, macros, or functions.
- All exported content comes from `linux/wait.h`, including wait queue heads, wait entries, wake helpers, and `wait_event*()` macros.

## Control flow
There is no independent control flow. Preprocessing this header immediately includes `wait.h`, after which consumers use the normal wait queue flow.

## Dependencies
The only direct dependency is `linux/wait.h`. Any transitive dependencies are inherited from that header.

## Integration points
Source files that include `linux/wait_api.h` are integrated with the normal wait queue subsystem through this alias header. It may serve as a stable include boundary for generated or split API consumers.

## Risks
Because it has no include guard of its own, it relies on `wait.h` guards to prevent duplicate definitions. Any change in `wait.h` is exposed directly to `wait_api.h` consumers.

## Test/build signals
The build signal is that files including `linux/wait_api.h` compile exactly as if they included `linux/wait.h`. There are no separate runtime signals for this shim.
