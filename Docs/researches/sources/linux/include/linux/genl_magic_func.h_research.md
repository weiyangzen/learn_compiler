# Research: sources/linux/include/linux/genl_magic_func.h

## Purpose
This header performs macro-driven code generation for a generic-netlink family described by `GENL_MAGIC_INCLUDE_FILE`. It creates policies, parsers, serializers, operation tables, multicast groups, and registration helpers from repeated macro expansion.

## Important APIs/Data Structures
Generated artifacts include top-level `nla_policy` arrays, nested struct policies, `<struct>_from_attrs()` parsers, command-to-string mapping, `struct genl_ops` arrays, `struct genl_family`, multicast group arrays, and notification helpers. It uses field macros from `genl_magic_struct.h`, `GENL_op`, `GENL_notification`, `GENL_struct`, and debug printing helpers under `GENL_MAGIC_DEBUG`.

## Control Flow
The file intentionally redefines descriptor macros multiple times and includes the same descriptor file repeatedly. Each pass emits a different artifact: policies, conversion functions, op names, kernel genl ops/family state, skb serialization, and notifications.

## Dependencies
The header requires `GENL_MAGIC_FAMILY`, `GENL_MAGIC_VERSION`, and `GENL_MAGIC_INCLUDE_FILE` to be defined before inclusion, and it depends on generic netlink, netlink attribute parsing, skb helpers, `linux/args.h`, and build assertions.

## Integration Points
It is used by DRBD-style generated generic netlink families that maintain one declarative message schema. Kernel builds get registration helpers; non-kernel debug builds can use fallback `pr_info`.

## Risks
The multi-include macro pattern is fragile: macro leakage, duplicate numbers, or descriptor mistakes generate hard-to-read compile errors. A static nested attribute table assumes serialized generic-netlink message processing.

## Test/Build Signals
Build the generated family with debug on/off and kernel/non-kernel contexts where applicable. Signals include unique enum assertions, netlink policy validation, parse failures for missing required attrs, invariant-change rejection, skb serialization, multicast notification delivery, and unregister cleanup.
