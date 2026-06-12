# Research: sources/linux/drivers/net/ethernet/sfc/falcon/tx.h

## Purpose
Declares internal Falcon TX-path helpers shared outside `tx.c`, primarily descriptor-length limiting and TSO enqueue support.

## Important APIs/data structures
- `ef4_tx_limit_len()` returns a NIC-safe DMA segment length for a TX descriptor based on queue, DMA address, and requested length.
- `ef4_enqueue_skb_tso()` declares a TSO enqueue helper that can mark whether SKB data has already been mapped.
- No data structures are defined in this header.

## Control flow
The header itself has no executable control flow. Its declarations indicate that TX mapping code delegates NIC-specific descriptor splitting to `ef4_tx_limit_len()` and that a TSO enqueue layer may be integrated before normal data mapping.

## Dependencies
- Includes `<linux/types.h>` for `dma_addr_t` and basic integer types.
- Relies on driver-visible `struct ef4_tx_queue` and kernel `struct sk_buff` declarations from including translation units.

## Integration points
- `tx.c` includes this header and calls the NIC-type `tx_limit_len` path while constructing descriptors.
- Any TSO-specific implementation must match `ef4_enqueue_skb_tso()` and cooperate with queue insert/unwind semantics.

## Risks
- The visible declaration of `ef4_enqueue_skb_tso()` can diverge from active TX behavior if TSO support is removed or compiled elsewhere; callers must not assume it is used by `tx.c`.
- `ef4_tx_limit_len()` is part of the hardware descriptor correctness boundary; wrong implementations can cross hardware DMA limits.

## Test/build signals
- Header consistency is verified by compiling TX translation units that include it.
- Functional signals come from TX descriptor construction and any TSO-specific tests in code that defines or calls these helpers.
