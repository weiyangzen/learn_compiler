# Research: sources/linux/net/handshake/genl.h

## Purpose
Provides the generated kernel header for the handshake generic netlink family.

## Important APIs/Data Structures
- Declares `handshake_nl_accept_doit()` and `handshake_nl_done_doit()`.
- Defines multicast group indices `HANDSHAKE_NLGRP_NONE` and `HANDSHAKE_NLGRP_TLSHD`.
- Declares external `struct genl_family handshake_nl_family`.

## Control Flow
No runtime logic exists in this header. It connects generated generic-netlink tables with handwritten handlers and registration code.

## Dependencies
- Generic netlink headers and `<uapi/linux/handshake.h>`.
- Generated from `Documentation/netlink/specs/handshake.yaml`.

## Integration Points
- Included by `genl.c` and `netlink.c`.
- The family declaration is used by notification, registration, and message creation helpers.

## Risks
- As generated code, it should remain synchronized with the YAML netlink spec.
- Multicast group index changes affect `handshake_genl_notify()` listener checks.

## Test/Build Signals
- Compile-time linkage between generated family and handwritten doit handlers is the main signal.
- No standalone tests are present.
