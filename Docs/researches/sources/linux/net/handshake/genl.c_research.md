# Research: sources/linux/net/handshake/genl.c

## Purpose
Defines the generated generic netlink family, policies, operations, and multicast groups for the handshake service.

## Important APIs/Data Structures
- `handshake_accept_nl_policy` validates `HANDSHAKE_A_ACCEPT_HANDLER_CLASS`.
- `handshake_done_nl_policy` validates DONE status, socket fd, and remote auth attrs.
- `handshake_nl_ops[]` maps `HANDSHAKE_CMD_ACCEPT` and `HANDSHAKE_CMD_DONE` to doit handlers.
- `handshake_nl_mcgrps[]` defines multicast groups, including `tlshd`.
- `handshake_nl_family` is the exported `genl_family`.

## Control Flow
There is no direct runtime logic beyond generic-netlink dispatch tables. Generic netlink validates incoming attributes, checks command flags, then invokes `handshake_nl_accept_doit()` or `handshake_nl_done_doit()` from `netlink.c`.

## Dependencies
- Generated from `Documentation/netlink/specs/handshake.yaml`.
- UAPI constants from `<uapi/linux/handshake.h>`.
- Doit declarations in `genl.h`.

## Integration Points
- Registered and unregistered by `netlink.c` module init/exit.
- Multicast group ids are used by `handshake_genl_notify()` to wake user-space agents.

## Risks
- The file is generated; manual edits can be lost or diverge from the YAML spec.
- Policy bounds must match uapi handler classes and attributes or agents may be rejected unexpectedly.

## Test/Build Signals
- Build fails if generated prototypes or uapi constants drift.
- Runtime requires generic netlink registration via `handshake_init()`.
