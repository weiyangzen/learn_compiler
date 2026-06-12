# Research: sources/linux/fs/lockd/netlink.h

## Purpose
`netlink.h` is the generated private header for lockd generic-netlink support. It declares the handlers and family object used by generated netlink registration code.

## Important APIs/Data Structures
The key declarations are `lockd_nl_server_set_doit()`, `lockd_nl_server_get_doit()`, and `extern struct genl_family lockd_nl_family`. It includes generic netlink headers and UAPI constants from `lockd_netlink.h`.

## Control Flow
This header has no runtime control flow. It provides prototypes consumed by `netlink.c` and by the file that implements the two doit handlers.

## Dependencies
It depends on netlink/generic-netlink types, `struct sk_buff`, `struct genl_info`, and UAPI lockd netlink command/attribute definitions.

## Integration Points
`netlink.c` includes this header to reference handlers. Lockd initialization code references `lockd_nl_family` for registration and unregistration. Handler implementations use the prototypes here to satisfy the generated registration table.

## Risks
Like `netlink.c`, this header is generated from the YAML spec and manual edits can be overwritten or desynchronize declarations. Prototype changes must match the generic-netlink dispatcher ABI.

## Test/Build Signals
Signals are compile-time: missing handlers or type mismatches fail the lockd build. Runtime signals come through the generated family in `netlink.c`.
