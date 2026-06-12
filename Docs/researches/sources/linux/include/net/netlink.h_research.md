# Research: sources/linux/include/net/netlink.h

## Purpose
Provides the core in-kernel netlink message and attribute construction, parsing, validation, notification, multicast, and policy helper API.

## Important APIs/Data Structures
Defines netlink attribute type values, range validation structures, validation modes, `struct nla_policy`, `struct nl_info`, policy-construction macros such as `NLA_POLICY_RANGE`, `NLA_POLICY_MIN/MAX`, `NLA_POLICY_MASK`, nested policy macros, and exact/min/max length helpers. Declares low-level parse/validate/reserve/put functions and many inline helpers for nlmsg sizing, payload access, attribute iteration, message put/end/cancel/free, multicast/unicast, `nla_type/data/len/ok/next`, parsing wrappers, typed getters/putters, nested attributes, strings, flags, bitfields, and skb extension ack integration.

## Control Flow
Senders allocate an skb, call `nlmsg_put()`, append attributes with `nla_put()` or nested helpers, then end, multicast, unicast, or cancel. Receivers validate with policy-driven `nla_validate()`/`nlmsg_validate()`, parse attributes into tables, then consume typed payloads through helpers. Notification helpers deliver messages to multicast groups with report and echo behavior.

## Dependencies
Depends on sk_buffs, netlink socket core, UAPI netlink headers, extended ACK reporting, string/memory helpers, alignment macros, GFP allocation, and per-family policy tables supplied by callers.

## Integration Points
Used by most networking control planes, including nftables and NetLabel, to exchange structured data with userspace. Attribute policy definitions in other headers rely on this API for untrusted input validation.

## Risks
Length and alignment handling are security-critical because netlink payloads are untrusted. Policy macros include compile-time type checks; bypassing them can allow invalid validation combinations. Message cancel/trim paths must be used after failed puts to avoid malformed skb output. Strict versus deprecated validation modes change compatibility behavior.

## Test/Build Signals
Build signals include broad networking users compiling against policy macros. Runtime signals include accepted valid messages, rejected malformed or trailing attributes under strict validation, correct extack errors, and successful multicast/unicast delivery.
