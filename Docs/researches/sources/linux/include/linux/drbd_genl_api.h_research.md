# Research: sources/linux/include/linux/drbd_genl_api.h

## Purpose
This header defines DRBD generic netlink family metadata and the DRBD-specific generic netlink message header.

## Important APIs/data structures
- `struct drbd_genlmsghdr` carries a minor identifier and a union used as request flags or reply return code.
- `DRBD_GENL_F_SET_DEFAULTS` marks requests that should set defaults.
- `enum drbd_state_info_bcast_reason` classifies state-info broadcasts such as status replies, state changes, helper pre/post events, and sync progress.
- `GENL_MAGIC_VERSION`, `GENL_MAGIC_FAMILY`, `GENL_MAGIC_FAMILY_HDRSZ`, and `GENL_MAGIC_INCLUDE_FILE` configure the generic netlink macro generator for DRBD.

## Control flow
Requests from userspace include this family header before nested attributes. Handlers interpret `minor` directly for minor-scoped operations or use `DRBD_NLA_CFG_CONTEXT` for resource/connection scoped operations. Replies reuse the union to return `ret_code`. Including `genl_magic_struct.h` expands the schema from `drbd_genl.h`.

## Dependencies
It includes `linux/drbd.h`, undefines a problematic `linux` macro, and depends on the `genl_magic_struct.h` framework plus the generated schema include.

## Integration points
It connects DRBD administrative messages to the generic netlink family named `drbd` and fixes the family header size used by generated code and userspace.

## Risks
The header layout is ABI-sensitive. Misinterpreting the union as flags versus return code will corrupt request/reply semantics. The `minor == ~0` convention requires callers to provide config context for non-minor operations.

## Test/build signals
Build coverage confirms the generator can include `drbd_genl.h`. Runtime signals include correctly decoded minor/context, request flags, and reply return codes over the DRBD netlink family.
