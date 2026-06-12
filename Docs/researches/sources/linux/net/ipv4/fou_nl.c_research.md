# Research: sources/linux/net/ipv4/fou_nl.c

## Purpose
`fou_nl.c` is generated Generic Netlink glue for the FOU family. It defines the netlink attribute validation policy and the command operation table, delegating all behavior to handlers implemented in `fou_core.c`. The comments identify it as generated from `Documentation/netlink/specs/fou.yaml`.

## Important APIs and Data Structures
- `fou_nl_policy[FOU_ATTR_IFINDEX + 1]` describes accepted attribute types for FOU commands.
- `fou_nl_ops[3]` maps `FOU_CMD_ADD`, `FOU_CMD_DEL`, and `FOU_CMD_GET` to their `.doit` and `.dumpit` handlers.
- The policy covers port, address family, inner IP protocol, encapsulation type, remote checksum flag, local/peer IPv4 and IPv6 addresses, peer port, and bound ifindex.
- The operation handlers are declared in `fou_nl.h` and implemented in `fou_core.c`.

## Control Flow
There is no runtime algorithm beyond static table construction. During FOU module registration, `fou_core.c` embeds these arrays in `fou_nl_family`. Generic Netlink validates command attributes according to `fou_nl_policy`, then dispatches to `fou_nl_add_doit()`, `fou_nl_del_doit()`, `fou_nl_get_doit()`, or `fou_nl_get_dumpit()`.

`FOU_CMD_ADD` and `FOU_CMD_DEL` require `GENL_ADMIN_PERM`. `FOU_CMD_GET` supports both direct lookup and dump, and does not set the admin permission flag. All operations use compatibility validation flags `GENL_DONT_VALIDATE_STRICT | GENL_DONT_VALIDATE_DUMP`, matching generated YNL behavior for this family.

## Dependencies
- `<net/netlink.h>` and `<net/genetlink.h>` provide `struct nla_policy` and `struct genl_small_ops`.
- `<uapi/linux/fou.h>` provides command and attribute identifiers.
- `fou_nl.h` provides handler prototypes and external declarations.
- The file depends on `fou_core.c` defining the named handlers at link time.

## Integration Points
- `fou_core.c` sets `.policy = fou_nl_policy`, `.small_ops = fou_nl_ops`, and `.n_small_ops = ARRAY_SIZE(fou_nl_ops)` in `fou_nl_family`.
- User-space YNL or generic netlink clients use the UAPI constants validated by this table to manage FOU/GUE UDP sockets.
- Regeneration is tied to `tools/net/ynl/ynl-regen.sh`; manual edits are expected to be overwritten.

## Risks
- Because this file is generated, hand edits can diverge from the YAML specification and be lost on regeneration.
- Policy errors affect the entire FOU control plane: a too-permissive attribute can pass bad data to `parse_nl_config()`, while a too-strict one can break valid user-space commands.
- The `FOU_ATTR_IPPROTO` minimum policy rejects protocol 0, so code relying on zero as unspecified must handle it before or after validation, not through the policy.
- The compatibility validation flags reduce strict netlink validation, so handler-side validation in `fou_core.c` remains important.

## Test and Build Signals
- Build failures here are usually missing UAPI constants, changed handler signatures, or genl structure changes.
- Netlink conformance tests should compare this generated file with `Documentation/netlink/specs/fou.yaml`.
- Runtime tests should verify that add/delete require admin permission and get/dump can enumerate configured FOU sockets.
- Attribute validation tests should exercise IPv4 and IPv6 address lengths, BE16 ports, signed ifindex, and invalid inner protocol value 0.
