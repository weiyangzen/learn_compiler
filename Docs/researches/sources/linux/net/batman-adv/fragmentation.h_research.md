# Research: sources/linux/net/batman-adv/fragmentation.h

## Purpose
Declares the fragmentation subsystem API and an inline timeout predicate for per-originator fragment chains.

## Important APIs/data structures
Public functions are `batadv_frag_purge_orig()`, `batadv_frag_skb_fwd()`, `batadv_frag_skb_buffer()`, and `batadv_frag_send_packet()`. The inline `batadv_frag_check_entry()` inspects a `struct batadv_frag_table_entry` for non-empty timed-out state using `BATADV_FRAG_TIMEOUT`.

## Control flow
Callers use `batadv_frag_check_entry()` as a purge callback to `batadv_frag_purge_orig()`. Incoming fragment paths buffer and possibly merge via `batadv_frag_skb_buffer()`, forwarding paths may bypass merge via `batadv_frag_skb_fwd()`, and transmit paths fragment via `batadv_frag_send_packet()`.

## Dependencies
Depends on core batman-adv types, Linux hlist/skb/type definitions, and timeout helper `batadv_has_timed_out()` from the core headers.

## Integration points
Connects originator cleanup, receive-path fragment handling, and unicast transmit MTU handling to the implementation in `fragmentation.c`.

## Risks
The `batadv_frag_skb_buffer()` signature changes `*skb` ownership and may set it to a merged skb or NULL; callers must implement the exact contract. Timeout checks only report expired non-empty entries, so purge callers must still hold the appropriate chain lock in implementation code.

## Test/build signals
Build verifies fragment table type visibility. Tests should validate that the inline timeout predicate is false for empty chains and true only for expired populated chains, and that callers handle all `batadv_frag_skb_buffer()` return/ownership combinations.
