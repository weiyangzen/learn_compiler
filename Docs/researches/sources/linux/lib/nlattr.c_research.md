# Research: sources/linux/lib/nlattr.c

## Purpose
`nlattr.c` implements generic Netlink attribute parsing, policy validation, copying/comparison helpers, and, when networking is enabled, socket-buffer attribute construction helpers.

## Important APIs/Data Structures
- Validation tables `nla_attr_len[]` and `nla_attr_minlen[]` define exact and minimum payload sizes for `enum nla_type`.
- `struct nla_policy` drives type, length, range, mask, nested-policy, and callback validation.
- `__nla_validate()`, `__nla_parse()`, `nla_policy_len()`, and `nla_find()` are the main parser-facing exports.
- String and memory helpers include `nla_strscpy()`, `nla_strdup()`, `nla_memcpy()`, `nla_memcmp()`, and `nla_strcmp()`.
- Under `CONFIG_NET`, reserve/put/append exports operate on `struct sk_buff`.

## Control Flow
Parsing funnels through `__nla_validate_parse()`, which clears the caller's table, walks attributes with `nla_for_each_attr`, rejects unknown/trailing data according to validation flags, and delegates per-attribute checks to `validate_nla()`. Type validation checks strict nested flags, fixed lengths, strings, binary lengths, nested arrays, bitfield selectors, ranges, masks, and custom callbacks. The skb helpers reserve aligned space, optionally add 64-bit padding, copy payloads, and return `-EMSGSIZE` on insufficient tailroom.

## Dependencies
This file depends on `net/netlink.h` for Netlink structures/macros, `linux/skbuff.h` for skb construction, `linux/nospec.h` for bounded policy indexing, and `struct netlink_ext_ack` helpers for detailed errors.

## Integration Points
Netlink families use these exports to parse userspace messages and build kernel replies. Nested policy recursion integrates with subsystem-specific nested schemas. `EXPORT_SYMBOL()` exposes most helpers to modules, while skb builders are compiled only with networking support.

## Risks
Policy recursion is capped at `MAX_POLICY_RECURSION_DEPTH`; incorrect nested policies can still reject valid input or recurse unexpectedly. Strict/non-strict validation differences preserve compatibility with old userspace but may admit malformed attributes. Fixed-size warnings are ratelimited, so repeated bad input may not be fully visible. skb construction helpers assume callers respect tailroom when using the double-underscore variants.

## Test/Build Signals
Builds with `CONFIG_NET` cover skb helper symbols; non-network builds cover parser/copy helpers. Useful tests include malformed lengths, trailing bytes, unknown type handling, nested arrays, signed/unsigned range validation, bitfield masks, string NUL handling, and 64-bit skb alignment paths.

