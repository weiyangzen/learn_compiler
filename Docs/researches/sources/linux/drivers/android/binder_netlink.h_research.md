# Research: sources/linux/drivers/android/binder_netlink.h

## Purpose
This generated header exposes the minimal internal definitions needed to reference the Binder generic-netlink family from C Binder code.

## Important APIs/Data Structures
- Anonymous enum containing `BINDER_NLGRP_REPORT`, the multicast group index.
- `extern struct genl_family binder_nl_family;` declaration for the family defined in `binder_netlink.c`.

## Control Flow
The header has no runtime control flow. It exists to let other Binder sources refer to the generated family and group indices without duplicating constants.

## Dependencies
- Generic netlink headers.
- UAPI Binder netlink header for family name/version/attribute definitions.

## Integration Points
- Included by `binder_netlink.c` and any future Binder code that needs to send or register Binder netlink messages.
- Serves as the internal counterpart to the public `<uapi/linux/android/binder_netlink.h>` contract.

## Risks
- It is generated code, so manual changes are not durable.
- Enum ordering and family declaration must remain consistent with the generated C file and UAPI definitions or publishers/subscribers will disagree about group ids.

## Test/Build Signals
- Generation comments point to the YNL regeneration pipeline, which is the maintenance path for this header.
- Build-time use is lightweight; mismatches usually surface as compile/link errors rather than runtime tests.
