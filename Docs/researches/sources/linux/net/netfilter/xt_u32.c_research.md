# Research: sources/linux/net/netfilter/xt_u32.c

## Purpose
`xt_u32.c` implements the `u32` match, a bytecode-like packet content matcher that reads 32-bit words and applies bit/shift/offset operations and value ranges.

## Important APIs/data structures
The match consumes `struct xt_u32`, containing tests made of locations, operations, and accepted value ranges. `u32_match_it()` interprets the tests; `u32_mt()` applies inversion; `u32_mt_checkentry()` validates array bounds.

## Control flow
For each test, the interpreter reads an initial 32-bit word from the skb, applies operations such as AND, left shift, right shift, and dynamic `@` offset indirection, then checks whether the result falls in one configured range. All tests must pass. Bounds checks prevent reads beyond `skb->len` and guard integer overflow.

## Dependencies
Dependencies include x_tables, skbuff `skb_copy_bits()`, and xt_u32 UAPI definitions.

## Integration points
Aliases `ipt_u32` and `ip6t_u32` expose the match. It lets users express protocol-specific byte tests without a dedicated match module.

## Risks
The mini-interpreter is sensitive to integer overflow and offset validation. It reads raw packet bytes, so users must account for protocol layout and fragmentation externally.

## Test/build signals
Build requires xtables. Tests should cover simple word comparisons, masks/shifts, dynamic offsets, multiple tests, multiple value ranges, inversion, out-of-bounds reads, overflow guards, and invalid ntests/nnums/nvalues rejection.
