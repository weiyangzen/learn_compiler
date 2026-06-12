# Research: sources/linux/net/sched/em_nbyte.c

## Purpose
`em_nbyte.c` implements `TCF_EM_NBYTE`, an extended match that compares an arbitrary byte sequence at a configured packet layer and offset.

## Important APIs and Data Structures
- `em_nbyte_ops` registers the ematch kind.
- `struct nbyte_data` combines `struct tcf_em_nbyte` with a flexible `pattern[]` payload.
- `tcf_get_base_ptr()` resolves the requested layer and `tcf_valid_offset()` checks skb bounds.

## Control Flow
`em_nbyte_change()` validates that the netlink payload contains the fixed header and the declared pattern length, then copies exactly header plus pattern bytes into private storage. `em_nbyte_match()` resolves the configured base layer, adds the offset, validates that the full pattern length is accessible, and compares packet bytes with the stored pattern using `memcmp()`.

## Dependencies
The module depends on TC ematch core registration, skb data access helpers, `tc_em_nbyte` UAPI definitions, and generic memory allocation/copy helpers.

## Integration Points
It is used as a predicate inside ematch trees. The generic ematch core handles expression parsing, inversion, destruction fallback for copied data, and dumping when no module-specific dump callback is present.

## Risks
The pattern length is trusted only after payload-size validation; malformed shorter payloads are rejected. Runtime offset failures simply return false. Matching is exact byte equality with no mask or endianness handling, so user space must encode bytes exactly as they appear in the skb.

## Test/Build Signals
Build signal is registration of `TCF_EM_NBYTE`. Runtime tests should cover invalid short payloads, zero or small pattern lengths as accepted by validation, layer resolution failure, offset bounds failure, exact match/mismatch, inversion via ematch flags, and use in compound expressions.
