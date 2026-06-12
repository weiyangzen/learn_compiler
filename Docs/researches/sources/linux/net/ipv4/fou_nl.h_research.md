# Research: sources/linux/net/ipv4/fou_nl.h

## Purpose
`fou_nl.h` is the generated header for the FOU Generic Netlink interface. It exposes the generated policy and operation arrays from `fou_nl.c` and declares the command handlers implemented by `fou_core.c`.

## Important APIs and Data Structures
- `extern const struct nla_policy fou_nl_policy[FOU_ATTR_IFINDEX + 1];`
- `extern const struct genl_small_ops fou_nl_ops[3];`
- Handler prototypes:
  - `fou_nl_add_doit(struct sk_buff *skb, struct genl_info *info)`
  - `fou_nl_del_doit(struct sk_buff *skb, struct genl_info *info)`
  - `fou_nl_get_doit(struct sk_buff *skb, struct genl_info *info)`
  - `fou_nl_get_dumpit(struct sk_buff *skb, struct netlink_callback *cb)`
- The include guard is `_LINUX_FOU_GEN_H`.

## Control Flow
The header has no executable control flow. It connects the generated netlink tables to the implementation by making the arrays and handlers visible across translation units. `fou_nl.c` defines the arrays and references the handler prototypes; `fou_core.c` includes this header to attach the arrays to `fou_nl_family` and provide matching handler definitions.

## Dependencies
- `<net/netlink.h>` and `<net/genetlink.h>` define netlink policy and operation types.
- `<uapi/linux/fou.h>` supplies FOU command and attribute constants used to size arrays and define family behavior.
- Users of this header must also have visible declarations for `struct sk_buff`, `struct genl_info`, and `struct netlink_callback`, supplied through the included netlink headers.

## Integration Points
- The header is included by `fou_nl.c`, the generated source, and `fou_core.c`, the runtime implementation.
- It is part of the generated YNL contract from `Documentation/netlink/specs/fou.yaml`.
- It lets `fou_core.c` remain the owner of behavior while generated files remain declarative.

## Risks
- Handler signature drift between generated prototypes and `fou_core.c` definitions causes compile-time failures.
- Array sizes are tied to current UAPI constants and command count; changes in `fou.yaml` or `<uapi/linux/fou.h>` require regeneration.
- Manual edits are fragile because the file header explicitly says it is auto-generated.

## Test and Build Signals
- Compile coverage validates that the operation table in `fou_nl.c` can reference the declared handlers and that `fou_core.c` definitions match.
- Regeneration checks should ensure this header matches the YAML-generated output.
- Netlink runtime behavior is indirectly tested through the implementation in `fou_core.c`, not through this header alone.
