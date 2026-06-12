# Research: sources/linux/net/netfilter/xt_comment.c

## Purpose
`xt_comment.c` implements the `comment` match, a no-op match that lets users attach comments to rules.

## Important APIs/Data Structures
It consumes `struct xt_comment_info`, but the runtime matcher does not inspect the content.

## Control Flow
The match callback always returns true. Module init registers a single `NFPROTO_UNSPEC` revision-0 match and module exit unregisters it.

## Dependencies
The file depends only on x_tables, skb type declarations, and the comment UAPI header.

## Integration Points
The match is available across xtables families and exists for ruleset metadata rather than packet classification.

## Risks
There is no semantic validation of comment text in this file beyond central x_tables size checks. Any userspace display behavior is external.

## Test/Build Signals
Build x_tables and insert rules with comments across IPv4/IPv6 families. Verify the rule still matches every packet that reaches it and survives list/save/restore paths.
